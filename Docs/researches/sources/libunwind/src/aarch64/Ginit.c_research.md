# Research: sources/libunwind/src/aarch64/Ginit.c

## Purpose
This file builds the AArch64 local address space, defines the accessor callbacks used against local process state, and adds aggressive memory-validation logic so unwinding can probe suspect stack addresses more safely.

## Important APIs/Data Structures
- `unw_local_addr_space` and the internal `local_addr_space` object are defined here for non-remote-only builds.
- `uc_addr()` and `tdep_uc_addr()` map libunwind register numbers onto `ucontext_t` storage.
- `access_mem()`, `access_reg()`, `access_fpreg()`, `get_static_proc_name()`, and `aarch64_local_addr_space_init()` populate the address-space callback table.
- `tdep_init_mem_validate()` plus helpers such as `validate_mem()`, `msync_validate()`, `mincore_validate()`, and the last-good-address cache manage probing policy.

## Control Flow
The file first defines how registers are located in a captured context, then sets up optional page-validation machinery using pipe, `msync`, `mincore`, and cached-good-page tracking. After that it implements memory, integer-register, and FP-register access callbacks and finishes by wiring those callbacks into the singleton local address space and flushing cached unwind info.

## Dependencies
- Depends on libc and kernel interfaces such as `mmap`, `pipe2`, `fcntl`, `msync`, `mincore`, atomics, and thread-local storage.
- Depends on `unwind_i.h` for cursor/address-space types and on shared DWARF lookup helpers for proc-info and symbol-name resolution.
- Direct includes in the file: `<errno.h>`, `<stdlib.h>`, `<string.h>`, `<sys/mman.h>`, `<stdatomic.h>`, `"unwind_i.h"`.
- Locally defined functions or helpers include: `uc_addr`, `tdep_uc_addr`, `put_unwind_info`, `do_pipe2`, `set_pipe_flags`, `do_pipe2`, `open_pipe`, `write_validate`, `msync_validate`, `mincore_validate`, ....

## Integration Points
- `Ginit_local.c`, `Gtrace.c`, `Gregs.c`, and `Gresume.c` all rely on the callback table built here.
- The ptrauth-mask accessor stub and memory validation cache make this file the policy center for local AArch64 probing.
- The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant.

## Risks
- The validation code is intentionally platform-sensitive; kernel behavior differences around `msync`, `mincore`, or pipe probing can change what frames are considered readable.
- Because this file owns the local callback table, any accessor mistake affects every local unwind, trace, and resume path.
- The mix of atomics and thread-local caches makes correctness dependent on careful process-wide initialization.
- The listed source is 462 lines long, so review effort should be scaled to a relatively large implementation surface.

## Test/Build Signals
The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant. This file has no embedded tests; its health is inferred from broad local-unwind, backtrace, and resume coverage.
