# Research: sources/linux/arch/sparc/include/asm/unistd.h

## Purpose
SPARC syscall-number and feature-selection header layered on top of the UAPI syscall list.

## Important APIs/Data Structures
- Key macros/constants: `NR_syscalls`, `__NR_time`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_OLD_READDIR`, `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_ALARM`, `__ARCH_WANT_SYS_GETHOSTNAME`, `__ARCH_WANT_SYS_PAUSE`, and 20 more.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: `<uapi/asm/unistd.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
