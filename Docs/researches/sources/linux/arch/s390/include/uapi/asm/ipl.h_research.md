# Research: sources/linux/arch/s390/include/uapi/asm/ipl.h

## Purpose

Defines the userspace-visible IPL/re-IPL parameter block layouts, flags, and component record formats used to drive boot configuration.

## Important APIs/Data Structures

- Primary data structures: `struct ipl_pl_hdr`, `struct ipl_pb_hdr`, `struct ipl_pb0_common`, `struct ipl_pb0_fcp`, `struct ipl_pb0_nvme`, `struct ipl_pb0_ccw`, ....
- Enumerations: `enum ipl_pbt`, `enum ipl_rbt`.
- Key macros/constants: `_ASM_S390_UAPI_IPL_H`, `IPL_PL_FLAG_IPLPS`, `IPL_PL_FLAG_SIPL`, `IPL_PL_FLAG_IPLSR`, `IPL_PL_FLAG_SBP`, `IPL_PB0_FLAG_LOADPARM`, `IPL_PB0_FCP_OPT_IPL`, `IPL_PB0_FCP_OPT_DUMP`, ....
- Direct dependencies pulled into the interface: `<linux/types.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<linux/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. The source itself is 209 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
