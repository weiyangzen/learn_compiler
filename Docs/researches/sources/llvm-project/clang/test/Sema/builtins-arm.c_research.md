# Research: sources/llvm-project/clang/test/Sema/builtins-arm.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm.c`
Purpose: catch semantic checks for a large ARM builtin surface beyond exclusives: `__clear_cache`, ABI-sensitive `__builtin_va_list`, barrier/prefetch immediates, coprocessor builtins requiring constant integers, DSP/saturation/vector ACLE builtins, and VFP rounding-mode ranges. Dependencies/config: runs twice on `armv7`, once default ABI and once `apcs-gnu`, and includes `<arm_acle.h>` for vector typedefs like `int16x2_t`. Integration role: validates Sema’s builtin signatures, constant-expression enforcement, ABI-dependent builtin types, and range diagnostics. Risk/study note: the file is dense and intentionally heterogeneous; reading by function family (`test6`, `test_9_*`, `test_VFP`) is the easiest way to separate signature checking from target/ABI behavior.
