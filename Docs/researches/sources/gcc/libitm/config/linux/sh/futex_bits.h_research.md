# Research: sources/gcc/libitm/config/linux/sh/futex_bits.h

## Purpose
Implements the SuperH-specific futex syscall wrapper for Linux, including an instruction padding workaround for an SH-4 silicon bug. It is a low-level synchronization support file for the Linux lock implementation.

## Important APIs/Data Structures
Defines `SYSCALL_WITH_INST_PAD` and `sys_futex0(std::atomic<int> *addr, int op, int val)`. The syscall wrapper binds arguments to SH registers `r3`-`r7` and uses `trapa #0x14` followed by padding instructions.

## Control Flow
The wrapper loads arguments, executes the padded trap sequence, and returns the syscall status value directly. The extra `or r0,r0` instructions are not logical work; they are pipeline padding mandated by the documented silicon issue.

## Dependencies
Depends on `<sys/syscall.h>`, SH inline assembly constraints, and callers in `config/linux/futex.cc`. The returned status semantics must align with how `futex.cc` interprets negative errno values.

## Integration Points
This file is the SH-specific syscall backend beneath `futex_wait`/`futex_wake`, and therefore underneath the Linux `gtm_rwlock` implementation.

## Risks
The silicon workaround is easy to remove accidentally because it looks redundant. Any mistake in the trap sequence or error-return convention would only show under contended locking on SH Linux.

## Test/Build Signals
Build success on SH toolchains is the first signal. Runtime locking tests on SH hardware or faithful emulation are needed to validate both the futex behavior and the instruction-padding workaround.
