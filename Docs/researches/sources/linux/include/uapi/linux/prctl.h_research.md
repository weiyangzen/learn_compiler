# Research: sources/linux/include/uapi/linux/prctl.h

## Purpose
Defines the option numbers, flags, and supporting structures for the `prctl(2)` process-control syscall.

## Important APIs/Data Structures
Important APIs include process-death signal, dumpability, unaligned/FPU/endian controls, seccomp, capability bounding/ambient controls, `PR_SET_MM` with `struct prctl_mm_map`, no-new-privs, THP disable, speculation controls, ARM SVE/SME/PAC/tagged address controls, syscall user dispatch, scheduler core controls, memory-deny-write-execute, VMA naming, auxv access, RISC-V vector controls, shadow-stack controls, futex hash, rseq slice extension, and CFI controls.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `prctl_mm_map`. Representative enums: none found in this header. Representative macros: `_LINUX_PRCTL_H`, `PR_SET_PDEATHSIG`, `PR_GET_PDEATHSIG`, `PR_GET_DUMPABLE`, `PR_SET_DUMPABLE`, `PR_GET_UNALIGN`, `PR_SET_UNALIGN`, `PR_GET_KEEPCAPS`, `PR_SET_KEEPCAPS`, `PR_GET_FPEMU`, `PR_SET_FPEMU`, `PR_GET_FPEXC`, `PR_SET_FPEXC`, `PR_GET_TIMING`, `PR_SET_TIMING`, `PR_SET_NAME`.

## Control Flow
Userspace calls `prctl(option, arg2, arg3, arg4, arg5)`; the kernel dispatches by option number, interprets the option-specific flags or pointers, mutates task/mm/thread state, and returns state for get-style options.

## Dependencies
Includes `linux/types.h`; most arguments are syscall scalar values or pointers whose detailed validation is implemented in kernel code. Direct includes: `linux/types.h`. Include guard: `_LINUX_PRCTL_H`.

## Integration Points
Used broadly by runtimes, sandboxes, libc, debuggers, JITs, language VMs, architecture-specific feature probing, and security hardening tools.

## Risks
This is a high-compatibility syscall namespace. Reusing option numbers, changing flag masks, or failing architecture gating can break real applications; pointer arguments such as `prctl_mm_map` require careful size and privilege validation.

## Test/Build Signals
Signals include syscall ABI selftests, seccomp/no-new-privs/runtime tests, architecture feature selftests, compat syscall tests, and compile checks for newly exposed option constants.
