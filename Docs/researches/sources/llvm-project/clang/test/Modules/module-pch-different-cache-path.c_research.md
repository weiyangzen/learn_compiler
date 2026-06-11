# Research: sources/llvm-project/clang/test/Modules/module-pch-different-cache-path.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module-pch-different-cache-path.c`
Purpose/role: checks PCH loading rejects mismatched module cache paths unless explicitly allowed. Important symbols/configuration: build `pch-typedef.h.gch` with one cache path, then include it with a different `-fmodules-cache-path`; expect an error unless `-fallow-pch-with-different-modules-cache-path` is passed. Dependencies/integration: `%S/Inputs/pch-typedef.h`. Risks/study notes: PCH/module cache path is part of compatibility unless user opts out.
