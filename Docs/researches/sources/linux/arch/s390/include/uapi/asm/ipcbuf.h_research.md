# Research: sources/linux/arch/s390/include/uapi/asm/ipcbuf.h

## Purpose

Defines the userspace ABI surface for s390 `ipcbuf`, exposing constants, structures, or export metadata that must remain stable across kernel releases.

## Important APIs/Data Structures

- Key macros/constants: `__S390_IPCBUF_H__`.
- Direct dependencies pulled into the interface: `<linux/posix_types.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<linux/posix_types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. The source itself is 31 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
