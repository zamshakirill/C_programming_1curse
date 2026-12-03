# Практическое задание 9. Git

**Выполнил:** Kirill Zamsha  
**Репозиторий:** [zamshakirill/C_programming_1curse](https://github.com/zamshakirill/C_programming_1curse)  
**Папка с работой:** `Prog_C/lab9_git`  
**Среда выполнения:** Windows, PowerShell, Git, GitHub, Notepad / VS Code

---

## Цель работы

Освоить базовые и продвинутые приёмы работы с Git и GitHub: создание репозитория, индексацию и коммиты, просмотр истории, работу с ветками, сравнение версий, слияние веток, разрешение merge-конфликтов и отправку изменений в удалённый репозиторий.

> В работе используется ветка `main` вместо `master`: именно она создаётся по умолчанию на GitHub. Поэтому в некоторых командах ниже вместо `master` указан `main`.

> Изначально папка `lab9_git` была создана в корне репозитория, а затем перенесена в `Prog_C/lab9_git`, чтобы все лабораторные работы лежали в одной папке. Перенос выполнен командой `git mv`, поэтому история Git сохранилась.

---

## 0. Начальная настройка

### 0.1. Клонирование репозитория и настройка пользователя

Репозиторий был склонирован на компьютер, после чего настроены имя и почта автора коммитов:

```bash
git clone https://github.com/zamshakirill/C_programming_1curse.git
cd C_programming_1curse
git config --global user.name "Kirill Zamsha"
git config --global user.email "zamsha.kirill00@gmail.com"
```

Затем внутри репозитория создана папка для лабораторной работы:

```bash
mkdir lab9_git
cd lab9_git
```

![Клонирование репозитория и настройка Git](screenshots3/11.png)

*Рис. 1. Клонирование репозитория, настройка `user.name` и `user.email`, создание папки `lab9_git`.*

### 0.2. Настройка редактора и создание README.md

В качестве редактора для Git был выбран Notepad, также создан файл `README.md`:

```bash
git config --global core.editor notepad
New-Item -Path "README.md" -ItemType File
```

![Настройка редактора и создание README.md](screenshots3/22.png)

*Рис. 2. Настройка `core.editor notepad` и создание файла `README.md`.*

---

## 1. Оценка 3: базовые команды Git

### 1.1. Проверка ветки и журнала до первого коммита

```bash
git status
git log
```

`git status` показал, что мы находимся на ветке `main`, коммитов ещё нет, а `README.md` является неотслеживаемым файлом. `git log` завершился ошибкой, потому что в репозитории ещё не было ни одного коммита:

```text
On branch main
No commits yet
Untracked files:
  README.md

fatal: your current branch 'main' does not have any commits yet
```

![git status и git log до первого коммита](screenshots3/3_12.png)

*Рис. 3. Вывод `git status` и `git log` до создания первого коммита.*

> **Ответ:** на ветке `main` коммитов нет; `git log` не может показать историю, пока не создан хотя бы один коммит.

### 1.2. Создание sort.c, индексация и первый коммит

В файл `sort.c` была добавлена только функция сортировки пузырьком:

```c
/* Сортировка пузырьком */
void bubble_sort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int tmp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = tmp;
            }
        }
    }
}
```

![Код функции сортировки в sort.c](screenshots3/sort_com.png)

*Рис. 4. Файл `sort.c` с функцией сортировки.*

Далее были выполнены команды:

```bash
git status
git add .
git status
git commit -m "Add sort.c"
git status
```

Первый вызов `git add` без указания файла выдал сообщение `Nothing specified, nothing added.`, после чего файлы были добавлены в индекс командой `git add .`.

![Индексация и первый коммит](screenshots3/3_3-8.png)

*Рис. 5. Шаги 3–8: создание `sort.c`, `git status`, `git add`, повторный `git status`, первый коммит и проверка чистого рабочего дерева.*

Вывод после индексации:

```text
Changes to be committed:
  new file: README.md
  new file: sort.c
```

Первый коммит:

```text
[main (root-commit) 95cf21d] Add sort.c
2 files changed, 11 insertions(+)
create mode 100644 lab9_git/README.md
create mode 100644 lab9_git/sort.c
```

После коммита `git status` показал `nothing to commit, working tree clean`.

### 1.3. Изменение файла и второй коммит

В `sort.c` был добавлен комментарий. После редактирования:

```bash
git status
git add sort.c
git status
notepad sort.c
git commit -m "Update comm sort.c"
```

`git status` показал файл в разделе `Changes not staged for commit`, после `git add` — в разделе `Changes to be committed`. Второй коммит получил хеш `9c1b5a2`.

![Изменение файла, индексация и второй коммит](screenshots3/3_9-14.png)

*Рис. 6. Шаги 9–14: добавление комментария, `git status`, `git add`, повторный `git status`, ещё одно изменение и коммит `Update comm sort.c`.*

Изменённый вариант файла:

![sort.c после добавления комментария](screenshots3/sort_com2.png)

*Рис. 7. Файл `sort.c` после добавления комментария.*

### 1.4. Журнал, последний коммит и push

```bash
git status
git log
git add sort.c
git commit -m "Stage and commit in sort.c"
git push
```

В журнале уже видны два коммита: `9c1b5a2` и `95cf21d`. После ещё одного изменения файла был создан коммит `c3a1911`, а затем изменения отправлены на GitHub:

```text
[main c3a1911] Stage and commit in sort.c
1 file changed, 1 insertion(+), 1 deletion(-)

To https://github.com/zamshakirill/C_programming_1curse.git
 * [new branch]      main -> main
```

![Журнал, третий коммит и push](screenshots3/3_15-17.png)

*Рис. 8. Шаги 15–17: `git status`, `git log`, коммит `Stage and commit in sort.c` и первый `git push`.*

---

## 2. Ветки

### 2.1. Создание ветки mybranch

```bash
git branch mybranch
git branch
git switch mybranch
git status
```

Вывод `git branch`:

```text
* main
  mybranch
```

После переключения:

```text
Switched to branch 'mybranch'
On branch mybranch
nothing to commit, working tree clean
```

![Создание и переключение на ветку mybranch](screenshots3/3b_1-11.png)

*Рис. 9. Шаги 1–11: создание ветки `mybranch`, переключение, проверка `git status`, создание и коммит `file1.txt`, просмотр журнала, возврат в `main`, создание и коммит `file2.txt`, просмотр журнала с `--all`.*

> **Ответ:** при переключении между `main` и `mybranch` вывод `git status` почти не меняется — изменяется только имя текущей ветки в первой строке, если рабочее дерево чистое.

### 2.2. Файлы в разных ветках

В ветке `mybranch` был создан файл `file1.txt` с текстом `Привет`, добавлен в индекс и закоммичен:

```bash
echo "Привет" > file1.txt
git add file1.txt
git commit -m "Add file1.txt"
```

Затем был выполнен возврат в `main` и создан файл `file2.txt`:

```bash
git switch main
echo "aboba2 file" > file2.txt
git add file2.txt
git commit -m "Add file2.txt"
```

Так как ветки разошлись, `git log --oneline --graph --all` показал два разных коммита:

```text
* 3b9936f (HEAD -> main) Add file2.txt
| * da76bc2 (mybranch) Add file1.txt
|/
* dd80d00 (origin/main) Update lab4_lab8
```

Попытка переключиться на `master` завершилась ошибкой, потому что главная ветка называется `main`:

```text
fatal: invalid reference: master
```

После этого использовалась команда `git switch main`.

> **Ответ:** да, при переключении на `mybranch` файл `file2.txt` пропадает, потому что он был создан только в ветке `main` и не существует в `mybranch`. Файлы, закоммиченные в одной ветке, не появляются в другой до слияния.

### 2.3. Сравнение веток и push ветки

```bash
git switch mybranch
git diff mybranch main
```

`git diff mybranch main` показывает разницу между ветками: в `mybranch` есть `file1.txt`, а в `main` — `file2.txt`.

В ветку `mybranch` были добавлены скриншоты, создан коммит `a027c4e` (`last screens`), после чего ветка отправлена на GitHub:

```bash
git add screenshots3
git commit -m "last screens"
git push -u origin mybranch
```

В удалённом репозитории появились две ветки: `main` и `mybranch`. Изменения `main` также были отправлены командой `git push`.

---

## 3. Оценка 4: работа с индексом и git diff

### 3.1. Добавление main() в sort.c

В ветке `mybranch` файл `sort.c` был перезаписан: в него добавлены `#include <stdio.h>` и функция `main()` с массивом и вызовом сортировки.

```bash
git switch mybranch
notepad sort.c
git diff
```

![Добавление main() и git diff](screenshots4/4_1-3.png)

*Рис. 10. Шаги 1–3: переключение на `mybranch`, добавление `main()` в `sort.c` и просмотр `git diff`.*

> **Ответ:** `git diff` показывает изменения рабочего дерева относительно индекса. В данном случае это добавленные строки `#include <stdio.h>`, `main()`, объявление массива, вызов `bubble_sort()` и вывод результата.

### 3.2. git diff и git diff --staged

```bash
git diff --staged
git add sort.c
git diff
git diff --staged
```

До индексации `git diff --staged` был пустым, потому что индекс совпадал с последним коммитом. После `git add sort.c`:

- `git diff` стал пустым — рабочее дерево совпало с индексом;
- `git diff --staged` показал те же изменения, которые были добавлены в индекс.

![git diff и git diff --staged](screenshots4/4_4-7.png)

*Рис. 11. Шаги 4–7: пустой `git diff --staged`, `git add sort.c`, пустой `git diff` и изменения в `git diff --staged`.*

> **Ответ:** `git diff` сравнивает рабочее дерево с индексом, а `git diff --staged` — индекс с последним коммитом (`HEAD`). Поэтому после `git add` обычный `diff` пустой, а `diff --staged` показывает подготовленные к коммиту изменения.

### 3.3. Удаление числа из массива

Из массива в `main()` было удалено одно число:

```c
int a[] = {4, 2};  // было
int a[] = {4};     // стало
```

![sort.c после удаления числа из массива](screenshots4/4_8.png)

*Рис. 12. Шаг 8: файл `sort.c` после удаления одного числа из массива.*

Затем снова проверены оба вида diff:

```bash
git diff
git diff --staged
```

![git diff и git diff --staged после удаления числа](screenshots4/4_9-10.png)

*Рис. 13. Шаги 9–10: `git diff` показывает удаление числа, а `git diff --staged` — ранее проиндексированное добавление `main()`.*

> **Ответ:** в индексе лежит версия файла с `main()` и массивом `{4, 2}`, а в рабочем дереве — версия с `{4}`. Поэтому `git diff` показывает удаление `2`, а `git diff --staged` — добавление `main()` с первоначальным массивом. Это две разные разницы: рабочее дерево ↔ индекс и индекс ↔ HEAD.

### 3.4. Файл в двух разделах git status

```bash
git status
```

`git status` показал `sort.c` дважды:

```text
Changes to be committed:
  modified: sort.c

Changes not staged for commit:
  modified: sort.c
```

Это означает, что в индексе есть одна версия файла, а в рабочем дереве — другая.

Чтобы убрать изменения из индекса, но сохранить их в рабочем дереве, была выполнена команда:

```bash
git restore --staged sort.c
git status
```

После этого `sort.c` остался только в разделе `Changes not staged for commit`.

![sort.c в двух разделах и restore --staged](screenshots4/4_12-15.png)

*Рис. 14. Шаги 12–15: `sort.c` одновременно в индексе и рабочем дереве, `git restore --staged sort.c`, повторный `git status` и коммит `Added main in sort.c`.*

Затем изменение было снова добавлено и закоммичено:

```bash
git add sort.c
git commit -m "Added main in sort.c"
```

```text
[mybranch 67c23e7] Added main in sort.c
1 file changed, 13 insertions(+), 2 deletions(-)
```

Журнал после коммита:

![git log после коммита Added main in sort.c](screenshots4/4_16.png)

*Рис. 15. Шаг 16: журнал коммитов в ветке `mybranch`.*

### 3.5. Добавление printf() и git restore

В `main()` была добавлена строка:

```c
printf("hello git\n");
```

![Добавление printf в sort.c](screenshots4/4_17-18.png)

*Рис. 16. Шаги 17–18: добавление `printf("hello git\n");` в `sort.c` и содержимое файла.*

После этого:

```bash
git status
git restore sort.c
git status
```

`git status` показал изменённый `sort.c`. Команда `git restore sort.c` отменила незакоммиченные изменения в рабочем дереве, вернув файл к состоянию из индекса/последнего коммита. После этого `git status` снова показал чистое рабочее дерево.

![printf, git restore и чистый status](screenshots4/4_19-23.png)

*Рис. 17. Шаги 19–23: `git status` с изменённым `sort.c`, `git restore sort.c`, проверка содержимого, повторный `git status` и `git push origin mybranch`.*

![Содержимое sort.c после git restore](screenshots4/4_21.png)

*Рис. 18. Шаг 21: файл `sort.c` после `git restore` — строка `printf` удалена, файл вернулся к состоянию из последнего коммита.*

> **Ответ:** после `git restore sort.c` строка `printf("hello git\n");` исчезла, потому что `git restore` без `--staged` восстанавливает файл из индекса, отбрасывая незакоммиченные изменения рабочего дерева.

Итоговое содержимое `sort.c`:

![Итоговый sort.c](screenshots4/sort4.png)

*Рис. 19. Итоговый файл `sort.c` с функцией сортировки и `main()`.*

Ветка `mybranch` была отправлена на GitHub:

```bash
git push origin mybranch
```

```text
a027c4e..67c23e7  mybranch -> mybranch
```

---

## 4. Ветки и fast-forward merge

### 4.1. Создание greeting.txt и ветки feature/uppercase

```bash
git switch main
notepad greeting.txt
git add greeting.txt
git commit -m "Add file greeting.txt"

echo "hello" > greeting.txt
git add greeting.txt
git commit -m "Add content to greeting.txt"

git branch feature/uppercase
git switch feature/uppercase
git status
```

После переключения на новую ветку `git status` показал:

```text
On branch feature/uppercase
nothing to commit, working tree clean
```

Затем файл был изменён на `HELLO`, добавлен и закоммичен:

```bash
echo "HELLO" > greeting.txt
git add greeting.txt
git commit -m "Add CONT_ent to greeting.txt"
```

![Создание greeting.txt и ветки feature/uppercase](screenshots4/4b_1-7.png)

*Рис. 20. Шаги 1–7: создание `greeting.txt`, коммит `Add file greeting.txt`, добавление `hello`, коммит `Add content to greeting.txt`, создание ветки `feature/uppercase`, переключение и коммит `Add CONT_ent to greeting.txt`.*

### 4.2. Сравнение веток и fast-forward merge

```bash
git branch
git log --oneline --graph --all
git switch main
cat greeting.txt
git diff main feature/uppercase
git merge feature/uppercase
cat greeting.txt
```

Вывод `git branch`:

```text
* feature/uppercase
  main
  mybranch
```

В `main` файл содержал `hello`, а в `feature/uppercase` — `HELLO`. Git определил файл как бинарный из-за кодировки UTF-16, поэтому `git diff` показал `Binary files ... differ`, а не построчную разницу. После слияния Git выполнил fast-forward:

```text
Updating ceef90a..a50def5
Fast-forward
 lab9_git/greeting.txt | Bin 16 bytes
 1 file changed, 0 insertions(+), 0 deletions(-)
```

После `git merge feature/uppercase` команда `cat greeting.txt` вывела `HELLO`.

![Сравнение веток и fast-forward merge](screenshots4/4b_8-14.png)

*Рис. 21. Шаги 8–14: `git branch`, `git log --oneline --graph --all`, переключение в `main`, `cat greeting.txt`, `git diff`, fast-forward merge и повторный `cat`.*

> **Ответ:** слияние прошло как fast-forward, потому что в `main` после создания ветки `feature/uppercase` не появилось новых коммитов. Git просто передвинул указатель `main` вперёд, на коммит `a50def5`, без создания отдельного merge-коммита.

### 4.3. Удаление ветки и слияние mybranch

После успешного слияния ветка `feature/uppercase` была удалена:

```bash
git branch -d feature/uppercase
```

![Удаление ветки feature/uppercase](screenshots4/4b_15.png)

*Рис. 22. Шаг 15: удаление ветки `feature/uppercase` после слияния.*

Затем в `main` была влита ветка `mybranch`:

```bash
git merge mybranch
git log --oneline --graph --all
git push origin main
```

На этот раз слияние не было fast-forward, потому что в `main` уже были коммиты с `greeting.txt`, а в `mybranch` — коммиты с `sort.c` и `file1.txt`. Был создан merge-коммит `ba5f6e5` (`Merge branch 'mybranch'`).

![Слияние mybranch и push main](screenshots4/4b_16-18.png)

*Рис. 23. Шаги 16–18: `git merge mybranch`, журнал с merge-коммитом `ba5f6e5` и `git push origin main`.*

> **Ответ:** `git log --oneline --graph --all` показывает merge-коммит `ba5f6e5`, у которого два родителя: коммит из `main` (`a50def5`) и коммит из `mybranch` (`67c23e7`). История стала нелинейной.

Документ с результатами работы был также добавлен и отправлен на GitHub коммитом `5147825` (`added screens4`).

---

## 5. Оценка 5: merge-конфликты

### 5.1. Конфликт в file.txt

В ветке `branch1` был создан файл `file.txt` с одним текстом, а в `main` — с другим:

```bash
git checkout -b branch1
echo "This is a relevant fact" > file.txt
git add file.txt
git commit -m "Add relevant fact in branch1"

git switch main
echo "This is an indispensable truth!" > file.txt
git add file.txt
git commit -m "Add indispensable truth in main"

git log --oneline --graph --all
```

История показала, что ветки разошлись:

```text
* b89a21b (HEAD -> main) Add indispensable truth in main
* db48b25 (branch1) Add relevant fact in branch1
* 5147825 (origin/main) added screens4
```

![Создание конфликтующих изменений в file.txt](screenshots5/5_1-6.png)

*Рис. 24. Шаги 1–6: создание ветки `branch1`, коммит `Add relevant fact in branch1`, переключение в `main`, коммит `Add indispensable truth in main` и просмотр журнала.*

Затем была выполнена попытка слияния:

```bash
git merge branch1
```

Git не смог автоматически выбрать версию файла, потому что в обеих ветках файл `file.txt` был добавлен независимо. Возник конфликт типа `both added`.

```text
CONFLICT (add/add): Merge conflict in lab9_git/file.txt
Automatic merge failed; fix conflicts and then commit the result.
```

`git status` показал незавершённое слияние и конфликтующий файл:

```text
You have unmerged paths.
  (fix conflicts and run "git commit")

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both added:      file.txt
```

![Конфликт при слиянии branch1](screenshots5/5_7-11.png)

*Рис. 25. Шаги 7–11: конфликт при `git merge branch1`, вывод `git status` с `both added: file.txt`, открытие файла в редакторе и push основной ветки.*

В файле появились маркеры конфликта:

```text
<<<<<<< HEAD
This is an indispensable truth!
=======
This is a relevant fact
>>>>>>> branch1
```

Конфликт был разрешён вручную в редакторе: маркеры конфликта удалены. После редактирования файл был добавлен в индекс и закоммичен:

```bash
git add file.txt
git commit
```

Был создан merge-коммит `61331af` (`Last ago`), у которого два родителя — `b89a21b` и `db48b25`. Журнал `git log --oneline --graph` показал нелинейную историю с точкой слияния. Изменения были отправлены в `origin/main`.

> **Примечание:** в `git status` были видны служебные файлы `.swp` от текстового редактора. Их не следует коммитить; для таких файлов лучше добавлять шаблоны в `.gitignore`.

### 5.2. Конфликт в mergesort.py

Сначала в `main` был создан файл `mergesort.py` с содержимым из `base.py`:

```python
def merge_sort(m):
    """Sort list m, using merge sort"""
    return m.sort()  # TODO: Replace with actual implementation
```

![Исходный mergesort.py из base.py](screenshots5/5b_1.png)

*Рис. 26. Шаг 1: файл `mergesort.py` с содержимым `base.py`.*

Затем файл был добавлен и закоммичен:

```bash
git add ./mergesort.py
git commit -m "Add base mergesort.py"
```

После этого создана ветка `Mergesort-Impl`, в которой файл заменён на реализацию из `righty.py`:

```bash
git checkout -b Mergesort-Impl
code ./mergesort.py
git add ./mergesort.py
git commit -m "Implement righty merge sort in Mergesort-Impl"
```

![Содержимое righty.py](screenshots5/5b_4.png)

*Рис. 27. Шаг 4: содержимое `mergesort.py` в ветке `Mergesort-Impl` — реализация `righty.py`.*

Версия `righty.py`:

```python
right = m[middle:]
left = m[:middle]
...
fourth = m[rightMiddle:]
return list(merge(first, second, third, fourth))
```

Затем был выполнен возврат в `main`, где файл заменён на реализацию из `lefty.py`:

```bash
git switch main
code ./mergesort.py
git add ./mergesort.py
git commit -m "Implement lefty merge sort in main"
```

Версия `lefty.py`:

```python
left = m[:middle]
right = m[middle:]
...
last = m[rightMiddle:]
return list(merge(first, second, third, last))
```

![Создание ветки Mergesort-Impl и двух версий файла](screenshots5/5b_1-7.png)

*Рис. 28. Шаги 1–7: коммит `base.py`, создание ветки `Mergesort-Impl`, коммит `righty`-версии, возврат в `main` и коммит `lefty`-версии.*

Журнал и список веток:

```bash
git log --oneline --graph --all
git branch
```

```text
* 2937b96 (HEAD -> main) Implement lefty merge sort in main
* c88458d Add base mergesort.py
* 61331af (origin/main) Last ago

  Mergesort-Impl
  branch1
* main
  mybranch
```

![Журнал и ветки перед слиянием mergesort](screenshots5/5b_8-9.png)

*Рис. 29. Шаги 8–9: журнал `git log --oneline --graph --all` и список веток `git branch`.*

Обе ветки изменяли одни и те же строки файла `mergesort.py`, поэтому при слиянии возник конфликт. Конфликт был разрешён вручную: в файле оставлена объединённая версия с функциями `merge_sort2` и `merge_sort4`. Слияние зафиксировано коммитом `57646e0` (`merge sort fix`).

После слияния файл был проверен и исправлен отдельным коммитом: в `merge_sort4` восстановлены недостающие строки разбиения (`last = m[rightMiddle:]`), рекурсивный вызов `merge_sort4(last)` и `return list(merge(first, second, third, last))`. Работоспособность обеих функций проверена на тестовых массивах.

```bash
git merge Mergesort-Impl
git branch
git push origin main
```

Повторный `git merge` показал `Already up to date`, так как слияние уже было выполнено. Изменения отправлены на GitHub:

```text
61331af..57646e0  main -> main
```

![Слияние Mergesort-Impl и push](screenshots5/5b_10-11.png)

*Рис. 30. Шаги 10–11: слияние `Mergesort-Impl`, список веток и `git push origin main`.*

> **Ответ:** конфликт возник потому, что `righty.py` и `lefty.py` меняют одни и те же участки файла: по-разному разбивают список на `left`/`right`, используют разные имена (`fourth` и `last`) и по-разному собирают результат. Git не может автоматически понять, какой вариант правильный, поэтому требуется ручное разрешение конфликта.

---

## 6. Итоговые результаты

В ходе работы были выполнены все три уровня задания:

- **Оценка 3:** создан репозиторий, настроен Git, созданы файлы `README.md` и `sort.c`, выполнены `status`, `add`, `commit`, `log`, `push`, созданы и отправлены ветки `main` и `mybranch`.
- **Оценка 4:** освоены `git diff`, `git diff --staged`, `git restore --staged`, `git restore`, показано, как один файл может одновременно находиться в индексе и рабочем дереве; выполнены fast-forward и обычное слияние веток.
- **Оценка 5:** созданы и разрешены два merge-конфликта: в `file.txt` и в `mergesort.py`; изучены маркеры конфликта и порядок действий при их разрешении.

### Основные изученные команды

```bash
git status
git add
git commit -m "message"
git log --oneline --graph --all
git branch
git switch
git switch -c
git diff
git diff --staged
git restore --staged
git restore
git merge
git push
git push -u origin <branch>
```

### Вывод

Git позволяет удобно фиксировать изменения, работать с несколькими ветками и объединять их. Ключевым моментом является разделение рабочего дерева, индекса и последнего коммита: команды `git diff` и `git diff --staged` показывают разные уровни изменений, а `git restore` и `git restore --staged` позволяют управлять ими независимо. При слиянии веток возможны конфликты, которые разрешаются вручную с последующей индексацией и коммитом.

---

## Приложение: соответствие скриншотов шагам

| Папка | Файл | Что показано |
|---|---|---|
| `screenshots3` | `11.png` | Клонирование, настройка Git, создание папки `lab9_git` |
| `screenshots3` | `22.png` | Настройка редактора, создание `README.md` |
| `screenshots3` | `3_12.png` | `git status` и `git log` до первого коммита |
| `screenshots3` | `sort_com.png` | Функция сортировки в `sort.c` |
| `screenshots3` | `3_3-8.png` | Шаги 3–8: `add`, `status`, первый коммит |
| `screenshots3` | `sort_com2.png` | `sort.c` после добавления комментария |
| `screenshots3` | `3_9-14.png` | Шаги 9–14: изменение файла, `add`, второй коммит |
| `screenshots3` | `3_15-17.png` | Шаги 15–17: журнал, третий коммит, `push` |
| `screenshots3` | `3b_1-11.png` | Создание `mybranch`, файлы `file1.txt`/`file2.txt`, журнал |
| `screenshots4` | `4_1-3.png` | Добавление `main()` в `sort.c`, `git diff` |
| `screenshots4` | `4_4-7.png` | `git diff` и `git diff --staged` |
| `screenshots4` | `4_8.png` | Удаление числа из массива |
| `screenshots4` | `4_9-10.png` | Diff после удаления числа |
| `screenshots4` | `4_12-15.png` | `sort.c` в двух разделах, `restore --staged`, коммит |
| `screenshots4` | `4_16.png` | Журнал после коммита `Added main in sort.c` |
| `screenshots4` | `4_17-18.png` | Добавление `printf("hello git\n")` |
| `screenshots4` | `4_19-23.png` | `git restore sort.c`, чистый `status`, `push` |
| `screenshots4` | `4_21.png` | Содержимое `sort.c` после `git restore` |
| `screenshots4` | `sort4.png` | Итоговый `sort.c` |
| `screenshots4` | `4b_1-7.png` | `greeting.txt`, ветка `feature/uppercase` |
| `screenshots4` | `4b_8-14.png` | Сравнение веток и fast-forward merge |
| `screenshots4` | `4b_15.png` | Удаление ветки `feature/uppercase` |
| `screenshots4` | `4b_16-18.png` | Слияние `mybranch`, журнал, `push` |
| `screenshots5` | `5_1-6.png` | Конфликтующие изменения в `file.txt` |
| `screenshots5` | `5_7-11.png` | Конфликт при слиянии `branch1` |
| `screenshots5` | `5b_1.png` | Исходный `mergesort.py` из `base.py` |
| `screenshots5` | `5b_4.png` | Версия `righty.py` |
| `screenshots5` | `5b_1-7.png` | Ветка `Mergesort-Impl` и две версии файла |
| `screenshots5` | `5b_8-9.png` | Журнал и список веток перед слиянием |
| `screenshots5` | `5b_10-11.png` | Слияние `Mergesort-Impl` и `push` |
