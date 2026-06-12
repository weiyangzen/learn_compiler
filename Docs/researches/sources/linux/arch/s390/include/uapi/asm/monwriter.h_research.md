# Research: sources/linux/arch/s390/include/uapi/asm/monwriter.h

## Purpose

Defines the userspace ABI surface for s390 `monwriter`, exposing constants, structures, or export metadata that must remain stable across kernel releases.

## Important APIs/Data Structures

- Primary data structures: `struct monwrite_hdr`.
- Key macros/constants: `_ASM_390_MONWRITER_H`, `MONWRITE_START_INTERVAL`, `MONWRITE_STOP_INTERVAL`, `MONWRITE_GEN_EVENT`, `MONWRITE_START_CONFIG`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It has no direct includes and therefore relies mainly on prior inclusion context or generic compiler-provided types/macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. The source itself is 32 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
