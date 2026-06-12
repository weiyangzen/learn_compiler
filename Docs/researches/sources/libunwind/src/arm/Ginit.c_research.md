# Research: sources/libunwind/src/arm/Ginit.c

## Purpose
This file builds the ARM local address space and defines the memory, register, and FP-register callbacks used when libunwind walks the current process.

## Important APIs/Data Structures
- `unw_local_addr_space` and `local_addr_space` are defined here for non-remote-only builds.
- `uc_addr()` and `tdep_uc_addr()` map ARM register numbers onto the captured context representation.
- `validate_mem()`, `access_mem()`, `access_reg()`, `access_fpreg()`, `get_static_proc_name()`, and `arm_local_addr_space_init()` provide the callback surface.

## Control Flow
The file maps register numbers into the local `ucontext_t`, maintains a small cache of recently validated pages, implements memory and register access callbacks on top of those mappings, and finally installs the callbacks into the singleton local address space before flushing cached unwind data.

## Dependencies
- Depends on libc memory routines and the target-private declarations from `unwind_i.h`.
- Depends on shared DWARF and symbol-resolution helpers for proc-info lookup and static-name resolution.
- Direct includes in the file: `<stdlib.h>`, `<string.h>`, `"unwind_i.h"`.
- Locally defined functions or helpers include: `uc_addr`, `tdep_uc_addr`, `get_dyn_info_list_addr`, `validate_mem`, `access_mem`, `access_reg`, `access_fpreg`, `get_static_proc_name`, `arm_local_addr_space_init`.

## Integration Points
- `Ginit_local.c`, `Gregs.c`, `Gstep.c`, `Gtrace.c`, and resume logic all call back through the accessors installed here.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- The page-validation cache is heuristic, so incorrect positive results can hide bad-address reads while incorrect negatives can truncate unwind results.
- This file is the single point where register-number conventions meet the native `ucontext` layout, so ABI drift is high risk.
- The listed source is 227 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. This file has no embedded tests; its health is inferred from broad local-unwind, backtrace, and resume coverage.
