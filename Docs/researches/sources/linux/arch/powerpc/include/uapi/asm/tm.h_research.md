# Research: sources/linux/arch/powerpc/include/uapi/asm/tm.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_TM_H, TM_CAUSE_PERSISTENT, TM_CAUSE_KVM_RESCHED, TM_CAUSE_KVM_FAC_UNAV, TM_CAUSE_RESCHED, TM_CAUSE_TLBI, TM_CAUSE_FAC_UNAV, TM_CAUSE_SYSCALL

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Notable compile-time symbols: _ASM_POWERPC_TM_H, TM_CAUSE_PERSISTENT, TM_CAUSE_KVM_RESCHED, TM_CAUSE_KVM_FAC_UNAV, TM_CAUSE_RESCHED, TM_CAUSE_TLBI, TM_CAUSE_FAC_UNAV, TM_CAUSE_SYSCALL, TM_CAUSE_MISC, TM_CAUSE_SIGNAL

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Dependencies are intentionally minimal to keep UAPI stable.

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
