# Research: sources/linux/arch/s390/include/asm/tpi.h

## Purpose

Provides s390-specific declarations for `tpi`, exposing the constants, layouts, and helper contracts that higher-level kernel code includes from this header.

## Important APIs/Data Structures

- Primary data structures: `struct tpi_info`, `struct tpi_adapter_info`.
- Key macros/constants: `_ASM_S390_TPI_H`.
- Direct dependencies pulled into the interface: `<linux/types.h>`, `<uapi/asm/schid.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<linux/types.h>`, `<uapi/asm/schid.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 37 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
