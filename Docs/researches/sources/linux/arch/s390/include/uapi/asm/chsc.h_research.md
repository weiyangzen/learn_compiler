# Research: sources/linux/arch/s390/include/uapi/asm/chsc.h

## Purpose

Defines the userspace ABI for `/dev/chsc`, including request/response areas and channel-subsystem ioctl payloads.

## Important APIs/Data Structures

- Primary data structures: `struct chsc_async_header`, `struct chsc_async_area`, `struct chsc_header`, `struct chsc_sync_area`, `struct chsc_response_struct`, `struct chsc_chp_cd`, ....
- Key macros/constants: `_ASM_CHSC_H`, `CHSC_SIZE`, `CHSC_IOCTL_MAGIC`, `CHSC_START`, `CHSC_INFO_CHANNEL_PATH`, `CHSC_INFO_CU`, `CHSC_INFO_SCH_CU`, `CHSC_INFO_CI`, ....
- Direct dependencies pulled into the interface: `<linux/types.h>`, `<linux/ioctl.h>`, `<asm/chpid.h>`, `<asm/schid.h>`.

## Control Flow

The header itself contains no runtime logic; the control flow lives in userspace issuing the declared ioctls or ABI records and in kernel subsystems decoding those structures field-for-field. The important property here is stable layout rather than local branching.

## Dependencies

It directly depends on `<linux/types.h>`, `<linux/ioctl.h>`, `<asm/chpid.h>`, `<asm/schid.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. The source itself is 144 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
