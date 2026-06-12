# Research: sources/linux/arch/powerpc/include/uapi/asm/papr-physical-attestation.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _UAPI_PAPR_PHYSICAL_ATTESTATION_H_, PAPR_PHYATTEST_MAX_INPUT, PAPR_PHY_ATTEST_IOC_HANDLE
- Declared types: struct papr_phy_attest_io_block

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/types.h>, #include <asm/ioctl.h>, #include <asm/papr-miscdev.h>
- Notable compile-time symbols: _UAPI_PAPR_PHYSICAL_ATTESTATION_H_, PAPR_PHYATTEST_MAX_INPUT, PAPR_PHY_ATTEST_IOC_HANDLE

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Direct includes: #include <linux/types.h>, #include <asm/ioctl.h>, #include <asm/papr-miscdev.h>

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
