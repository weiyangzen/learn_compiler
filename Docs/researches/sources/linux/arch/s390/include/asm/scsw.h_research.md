# Research: sources/linux/arch/s390/include/asm/scsw.h

## Purpose

Defines the packed subchannel-status-word formats and state/condition macros used by the s390 channel I/O layer.

## Important APIs/Data Structures

- Primary data structures: `struct cmd_scsw`, `struct tm_scsw`, `struct eadm_scsw`, `union scsw`.
- Key macros/constants: `_ASM_S390_SCSW_H_`, `SCSW_FCTL_CLEAR_FUNC`, `SCSW_FCTL_HALT_FUNC`, `SCSW_FCTL_START_FUNC`, `SCSW_ACTL_SUSPENDED`, `SCSW_ACTL_DEVACT`, `SCSW_ACTL_SCHACT`, `SCSW_ACTL_CLEAR_PEND`, ....
- Direct dependencies pulled into the interface: `<linux/types.h>`, `<asm/css_chars.h>`, `<asm/dma-types.h>`, `<asm/cio.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/types.h>`, `<asm/css_chars.h>`, `<asm/dma-types.h>`, `<asm/cio.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The header sits in the s390 channel-I/O ecosystem. It is consumed by code that talks to subchannels, channel paths, DASD or console-style devices, and its layouts must match the hardware and ioctl protocols exactly.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 1051 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
