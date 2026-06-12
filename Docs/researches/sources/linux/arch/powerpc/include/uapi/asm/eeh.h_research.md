# Research: sources/linux/arch/powerpc/include/uapi/asm/eeh.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_EEH_H, EEH_PE_STATE_NORMAL, EEH_PE_STATE_RESET, EEH_PE_STATE_STOPPED_IO_DMA, EEH_PE_STATE_STOPPED_DMA, EEH_PE_STATE_UNAVAIL, EEH_ERR_TYPE_32, EEH_ERR_TYPE_64

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Notable compile-time symbols: _ASM_POWERPC_EEH_H, EEH_PE_STATE_NORMAL, EEH_PE_STATE_RESET, EEH_PE_STATE_STOPPED_IO_DMA, EEH_PE_STATE_STOPPED_DMA, EEH_PE_STATE_UNAVAIL, EEH_ERR_TYPE_32, EEH_ERR_TYPE_64, EEH_ERR_FUNC_MIN, EEH_ERR_FUNC_LD_MEM_ADDR

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Dependencies are intentionally minimal to keep UAPI stable.

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
