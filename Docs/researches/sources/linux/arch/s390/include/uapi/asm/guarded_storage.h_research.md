# Research: sources/linux/arch/s390/include/uapi/asm/guarded_storage.h

## Purpose

Defines the userspace ABI surface for s390 `guarded storage`, exposing constants, structures, or export metadata that must remain stable across kernel releases.

## Important APIs/Data Structures

- Primary data structures: `struct gs_cb`, `struct gs_epl`.
- Key macros/constants: `_GUARDED_STORAGE_H`, `GS_ENABLE`, `GS_SET_BC_CB`, `GS_CLEAR_BC_CB`, `GS_BROADCAST`.
- Direct dependencies pulled into the interface: `<linux/types.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 78 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
