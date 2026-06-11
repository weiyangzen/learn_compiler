# Research: sources/llvm-project/clang/test/VFS/vfsroot-include.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/vfsroot-include.c`
Purpose: checks that when compiling from a VFS root, the main source file itself and included headers are resolved through the VFS, and undeclared real files remain inaccessible because fallthrough is disabled. `#include "not_real.h"` should succeed, while `"actual_header.h"` should fail. Risks/study: good example of VFS as the whole filesystem view, not just an include overlay.
