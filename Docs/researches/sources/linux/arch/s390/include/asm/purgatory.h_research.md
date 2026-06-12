# Research: sources/linux/arch/s390/include/asm/purgatory.h

## Purpose

Declares the purgatory integrity hook used by the s390 kexec handoff code to validate the relocation image before jumping into it.

## Important APIs/Data Structures

- Key macros/constants: `_S390_PURGATORY_H_`.
- Callable helpers or declarations: `verify_sha256_digest`.
- Direct dependencies pulled into the interface: `<linux/purgatory.h>`.

## Control Flow

The file mainly declares call boundaries rather than implementing them. Callers include the header to obtain prototypes or small wrappers, then transfer control into out-of-line s390 subsystem code elsewhere.

## Dependencies

It directly depends on `<linux/purgatory.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 17 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
