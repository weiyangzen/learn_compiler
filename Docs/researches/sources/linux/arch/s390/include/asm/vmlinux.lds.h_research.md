# Research: sources/linux/arch/s390/include/asm/vmlinux.lds.h

## Purpose

Defines s390 linker-script fragments that place boot-preserved data into dedicated sections consumed by the final kernel link.

## Important APIs/Data Structures

- Key macros/constants: `BOOT_DATA`, `BOOT_DATA_PRESERVED`.
- Direct dependencies pulled into the interface: `<asm/page.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<asm/page.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

It integrates with the memory-management and early-boot layers, shaping how generic MM and linker code specialize their behavior for s390.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 33 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
