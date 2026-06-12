# Research: sources/linux/arch/mips/include/asm/syscalls.h

## Purpose
Declares MIPS-only and compat syscall entry points that are implemented elsewhere. It acts as the shared prototype surface for signal-return, affinity, and 32-bit compatibility syscalls.

## Important APIs/Data Structures
Callable surface: `sys_sigreturn`, `sys_rt_sigreturn`, `sysm_pipe`, `mipsmt_sys_sched_setaffinity`, `mipsmt_sys_sched_getaffinity`, `sys32_fallocate`, `sys32_fadvise64_64`, `sys32_readahead`, `sys32_sync_file_range`, `sys32_rt_sigreturn`.

## Control Flow
No runtime control in the header; compile-time `CONFIG_COMPAT` selection determines whether the compat declarations are relevant to the build.

## Dependencies
Direct dependencies: `linux/linkage.h`, `linux/compat.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Included where syscall prototypes are needed, especially syscall table definitions and compat support code.

## Risks
Prototype drift is the main issue: mismatched calling conventions or missing compat declarations cause build failures or silent ABI breakage.

## Test/Build Signals
Extern or inline entry points exposed here include `sys_sigreturn`, `sys_rt_sigreturn`, `sysm_pipe`, `mipsmt_sys_sched_setaffinity`, `mipsmt_sys_sched_getaffinity`, `sys32_fallocate`, `sys32_fadvise64_64`, `sys32_readahead`.
