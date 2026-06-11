# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-default-arg-uninstantiated-crash.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-default-arg-uninstantiated-crash.cpp`
Purpose: no-diagnostic crash regression around default arguments in templates/constructor-like syntax. The synthetic `basic_string` and `operators()` call exercise a path where default arg handling previously crashed despite no unsafe-buffer warning being expected. Integration role is stability only. Study note: `expected-no-diagnostics` means analysis should stay inert.
