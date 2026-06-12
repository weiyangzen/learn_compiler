# Research: sources/linux/arch/powerpc/include/uapi/asm/epapr_hcalls.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _UAPI_ASM_POWERPC_EPAPR_HCALLS_H, EV_BYTE_CHANNEL_SEND, EV_BYTE_CHANNEL_RECEIVE, EV_BYTE_CHANNEL_POLL, EV_INT_SET_CONFIG, EV_INT_GET_CONFIG, EV_INT_SET_MASK, EV_INT_GET_MASK

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Notable compile-time symbols: _UAPI_ASM_POWERPC_EPAPR_HCALLS_H, EV_BYTE_CHANNEL_SEND, EV_BYTE_CHANNEL_RECEIVE, EV_BYTE_CHANNEL_POLL, EV_INT_SET_CONFIG, EV_INT_GET_CONFIG, EV_INT_SET_MASK, EV_INT_GET_MASK, EV_INT_IACK, EV_INT_EOI

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Dependencies are intentionally minimal to keep UAPI stable.

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
