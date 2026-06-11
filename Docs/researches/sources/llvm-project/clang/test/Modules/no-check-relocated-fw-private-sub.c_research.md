# Research: sources/llvm-project/clang/test/Modules/no-check-relocated-fw-private-sub.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-check-relocated-fw-private-sub.c`
Purpose/role: checks framework private submodule imports work with relocation checks disabled. Important symbols/configuration: frameworks `FW1` and `FW2`, `FW2.Private` in `module.private.modulemap`, TU imports `<FW1/FW1.h>` then `<FW2/FW2_Private.h>`, and expects module-import remarks only for `FW1` and `FW2`. Dependencies/integration: `-F` search paths plus `-fno-modules-check-relocated`. Risks/study notes: private submodule naming affects whether importing the private header maps to `FW2` or a separate module.
