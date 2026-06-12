# Research: sources/linux/arch/mips/include/asm/compat.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Functions/macros: is_compat_task.
Key structs/enums/typedefs: compat_stat, compat_statfs, compat_ipc64_perm, compat_semid64_ds, compat_msqid64_ds, compat_shmid64_ds, compat_sigaltstack, __compat_uid_t, __compat_gid_t, __compat_uid32_t, __compat_gid32_t, compat_sigset_word.
Important macros/constants: _ASM_COMPAT_H, __compat_uid_t, __compat_uid32_t, compat_statfs, compat_ipc64_perm, _COMPAT_NSIG, _COMPAT_NSIG_BPW, COMPAT_RLIM_INFINITY, COMPAT_UTS_MACHINE, __ARCH_COMPAT_FLOCK_EXTRA_SYSID, __ARCH_COMPAT_FLOCK_PAD, compat_sigaltstack.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_COMPAT_H, __compat_uid_t, __compat_uid32_t, compat_statfs, compat_ipc64_perm, _COMPAT_NSIG, _COMPAT_NSIG_BPW, COMPAT_RLIM_INFINITY.

## Dependencies
Direct includes: linux/thread_info.h, linux/types.h, asm/page.h, asm/ptrace.h, asm-generic/compat.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
