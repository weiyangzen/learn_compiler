# Research: sources/llvm-project/clang/test/Frontend/dependency-gen-has-include.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/dependency-gen-has-include.c`
Purpose: verifies dependency generation includes headers found via `__has_include`/`__has_include_next` and excludes missing ones/system ones in `-MMD`. Symbols/config: temp header tree, `next-header.h`. Deps/integration: preprocessor queries feeding depfile generation. Risks/study: feature-test includes must participate in deps even without direct `#include`.
