# Research: sources/llvm-project/clang/test/Driver/cl-include.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-include.c`
- Purpose: exercises clang-cl include-path construction and suppression rules.
- Key coverage: builtin resource includes, `%INCLUDE%` and `%EXTERNAL_INCLUDE%`, `-nostdinc`, `/X`, `/winsysroot`, `/external:env:`, and `/winsdkversion`.
- Dependencies/integration: environment variables plus `%clang_cl -###`.
- Risks/study notes: precedence between builtin, user, and external paths is a visible compatibility contract.
