# Research: sources/linux/arch/powerpc/include/uapi/asm/cputable.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _UAPI__ASM_POWERPC_CPUTABLE_H, PPC_FEATURE_32, PPC_FEATURE_64, PPC_FEATURE_601_INSTR, PPC_FEATURE_HAS_ALTIVEC, PPC_FEATURE_HAS_FPU, PPC_FEATURE_HAS_MMU, PPC_FEATURE_HAS_4xxMAC

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Notable compile-time symbols: _UAPI__ASM_POWERPC_CPUTABLE_H, PPC_FEATURE_32, PPC_FEATURE_64, PPC_FEATURE_601_INSTR, PPC_FEATURE_HAS_ALTIVEC, PPC_FEATURE_HAS_FPU, PPC_FEATURE_HAS_MMU, PPC_FEATURE_HAS_4xxMAC, PPC_FEATURE_UNIFIED_CACHE, PPC_FEATURE_HAS_SPE

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Dependencies are intentionally minimal to keep UAPI stable.

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
