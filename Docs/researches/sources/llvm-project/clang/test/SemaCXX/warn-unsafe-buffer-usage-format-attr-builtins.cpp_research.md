# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-format-attr-builtins.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-format-attr-builtins.cpp`
Purpose: checks unsafe-buffer diagnostics on format-attribute builtins, specifically `__builtin_os_log_format`, alongside normal `-Wformat` behavior. Important distinction: `std::string::c_str()` is accepted, but raw `char *` `%s` arguments trigger `-Wunsafe-buffer-usage-in-format-attr-call` with a null-termination note. Integration role is making sure format attribute metadata and unsafe-string analysis cooperate, especially after the cited PR correcting builtin attribute arguments. Study note: the file deliberately mixes formatting errors and unsafe-buffer warnings.
