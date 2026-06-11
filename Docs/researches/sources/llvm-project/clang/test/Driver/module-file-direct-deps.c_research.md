# Research: sources/llvm-project/clang/test/Driver/module-file-direct-deps.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/module-file-direct-deps.c`
- Purpose: validates `-fmodule-file-deps` forms and legacy mappings.
- Important configuration: explicit `direct`, `all`, `none`; legacy `-fmodule-file-deps` maps to `all`; `-fno-module-file-deps` suppresses emission.
- Dependencies/integration: tied to dependency-file generation flags `-MMD -MF`; checks what reaches cc1.
- Risks/study notes: useful reference for flag migration behavior and for proving the legacy booleans still canonicalize correctly.
