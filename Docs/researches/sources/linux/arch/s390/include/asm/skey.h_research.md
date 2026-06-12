# Research: sources/linux/arch/s390/include/asm/skey.h

## Purpose

Defines the storage-key region descriptor and initialization hook used to track protected memory ranges on s390.

## Important APIs/Data Structures

- Primary data structures: `struct skey_region`.
- Key macros/constants: `__ASM_SKEY_H`, `SKEY_REGION(_start, _end)`.
- Callable helpers or declarations: `__skey_regions_initialize`.
- Direct dependencies pulled into the interface: `<asm/rwonce.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<asm/rwonce.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 32 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
