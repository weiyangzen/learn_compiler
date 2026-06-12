# Research: sources/llvm-project/lldb/tools/intel-features/intel-mpx/test/main.cpp

## Purpose

`main.cpp` is the MPX-instrumented inferior program used to exercise `mpx-table` commands.

## Important APIs and Data Structures

- Global `size = 5`.
- `main` enables MPX management with `prctl(PR_MPX_ENABLE_MANAGEMENT)`, allocates pointer `a`, stores bounds, calls `func`, frees `a`, and exits.
- `func` stores bounds for `ptr` and `tmp`, mutates `tmp` to `0x2`, and has annotated breakpoint lines.

## Control Flow

At runtime the program exits early if kernel/CPU MPX management is unavailable. Otherwise it allocates a bounded pointer, enters `func` where both `a`/`tmp` are in different scopes across breakpoints, changes a pointer value to test metadata updates, then returns to main and frees the allocation.

## Dependencies

Depends on `<sys/prctl.h>`, MPX `PR_MPX_ENABLE_MANAGEMENT`, GCC `__builtin___bnd_store_ptr_bounds`, calloc/free, and compiler flags from the Makefile.

## Integration Points

Provides concrete target state for `TestMPXTable.py` to inspect and modify through LLDB plugin commands.

## Risks

MPX support is hardware, kernel, compiler, and runtime dependent. The pointer cast to `0x2` is deliberate for testing but would be invalid for dereference. Builtin calls are guarded for GCC non-Intel compiler only.

## Test and Build Signals

Build signals include successful compilation with MPX flags. Runtime signals include not exiting before breakpoints, expected scoped variable availability, pointer value `0x2` after mutation, and valid bound-table entries.
