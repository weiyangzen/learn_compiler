# Research: sources/llvm-project/clang/test/VFS/include-virtual-from-real.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/include-virtual-from-real.c`
Purpose: reciprocal test showing a real filesystem header can include a virtual header provided by overlay. The temporary `include_not_real.h` includes `"not_real.h"`, and `foo()` calls `bar()`. Integration role is real-to-virtual include direction.
