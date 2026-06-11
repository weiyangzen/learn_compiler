# Research: sources/llvm-project/clang/test/Index/single-file-parse-include-macro.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/single-file-parse-include-macro.c`
Purpose: verify `-single-file-parse` still resolves a macro-expanded include filename. The split-file payload defines `HEADER2_H` in `header1.h`, then `tu.c` includes `"header1.h"` and `#include HEADER2_H`; `CHECK-NOT` asserts there is no expected-filename error. Integration role: tests preprocessor behavior when parsing only the main file plus reachable headers.
