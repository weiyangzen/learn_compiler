# Research: sources/linux/arch/sparc/kernel/process.c

## Purpose
This file provides the architecture-neutral SPARC syscall entry wrappers for `fork`, `vfork`, `clone`, and `clone3`. Its job is to translate register-based SPARC syscall arguments into `struct kernel_clone_args`, synchronize register-window state before cloning, and preserve SPARC-specific return-value conventions around restartable syscalls.

## Important APIs/Data Structures
- `sparc_fork()`, `sparc_vfork()`, `sparc_clone()`, `sparc_clone3()`: exported syscall-side entrypoints used by low-level trap/syscall code.
- `struct kernel_clone_args`: the main handoff structure into `kernel_clone()` or `sys_clone3()`.
- `struct pt_regs`: source of incoming syscall arguments, especially `UREG_I0`..`UREG_I4`, `UREG_FP`, and `UREG_G1`.
- `synchronize_user_stack()`: architecture helper that flushes SPARC register windows before the kernel duplicates task state.

## Control Flow
Each wrapper starts by calling `synchronize_user_stack()` so the userspace-visible register-window stack is coherent before `copy_thread()` runs. `sparc_fork()` and `sparc_vfork()` build fixed `kernel_clone_args` values, reuse the parent frame pointer as the child stack, call `kernel_clone()`, and restore `%i1` on restart-style failures because SPARC child setup can clobber it. `sparc_clone()` decodes flags and TLS from registers, branches on `TIF_32BIT` to choose native versus compat pointer decoding for `pidfd` and TID pointers, chooses either an explicit child stack or the parent frame pointer, then performs the same restart fixup. `sparc_clone3()` is simpler: it synchronizes windows, treats `%i0/%i1` as a userspace `clone_args` pointer and size, and forwards directly to `sys_clone3()`.

## Dependencies
- Linux process core: `kernel_clone()`, `sys_clone3()`, `SIGCHLD`, `CLONE_VFORK`, `CLONE_VM`, `CLONE_SETTLS`.
- SPARC ABI definitions from `kernel.h` and `struct pt_regs` register indices.
- Compat support via `compat_ptr()` and `TIF_32BIT`.

## Integration Points
This file sits between SPARC syscall trap handling and architecture-specific thread duplication in `process_32.c` or `process_64.c`. Its assumptions about stack selection and register restoration are matched by `copy_thread()` in those files, especially the SunOS-style child/parent return convention for non-`clone3` calls.

## Risks
The file depends on fragile register conventions: `%i1` must be restored on restartable errors, and `%fp` is treated as the implicit inherited child stack unless callers provide an explicit one. Any mismatch with `copy_thread()` or with compat pointer decoding would corrupt child task setup. Because SPARC register windows can leave live register state off-stack, skipping `synchronize_user_stack()` would make child state inconsistent.

## Test/Build Signals
There are no self-tests in the file. Build-time signals are the direct inclusion of syscall headers and `CONFIG_COMPAT` branches. Runtime confidence comes from successful process creation paths on both native and compat tasks and from matching return semantics with the architecture-specific `copy_thread()` implementations.
