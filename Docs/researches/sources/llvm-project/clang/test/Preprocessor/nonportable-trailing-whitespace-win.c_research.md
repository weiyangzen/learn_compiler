# Research: sources/llvm-project/clang/test/Preprocessor/nonportable-trailing-whitespace-win.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/nonportable-trailing-whitespace-win.c`
Purpose: Windows-only test for portability warnings on include paths with trailing whitespace/dots that still resolve on the filesystem. Important includes are `"simple.h "`, `"simple.h."`, and `"simple.h"`. Integration role: checks warning-only behavior under `-Wnonportable-include-path` with no file-not-found errors on Windows. Study note: this documents a platform-specific path normalization hazard.
