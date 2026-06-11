# Research: sources/llvm-project/clang/test/Frontend/dashE-sysincludes.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/dashE-sysincludes.cpp`
Purpose: tests `-E -fkeep-system-includes` keeps system includes textual while expanding user includes. Symbols/config: local `dashE.h`, system `<a.h>`. Deps/integration: preprocessor include categorization. Risks/study: hybrid expansion/preservation semantics are easy to invert.
