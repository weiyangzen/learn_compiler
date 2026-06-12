# Research: sources/linux/arch/s390/include/uapi/asm/chpid.h

## Purpose

Defines the userspace ABI surface for s390 `chpid`, exposing constants, structures, or export metadata that must remain stable across kernel releases.

## Important APIs/Data Structures

- Primary data structures: `struct chp_id`.
- Key macros/constants: `_UAPI_ASM_S390_CHPID_H`, `__MAX_CHPID`.
- Direct dependencies pulled into the interface: `<linux/string.h>`, `<linux/types.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<linux/string.h>`, `<linux/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. The source itself is 23 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
