# Research: sources/linux/arch/s390/include/asm/user.h

## Purpose

Defines the s390 `struct user` layout exported to classic debugging interfaces and core-dump tooling.

## Important APIs/Data Structures

- Primary data structures: `struct user`.
- Key macros/constants: `_S390_USER_H`.
- Direct dependencies pulled into the interface: `<asm/page.h>`, `<asm/ptrace.h>`.

## Control Flow

The file is declarative. Including code consumes the constants and structure layouts directly, so the effective control flow is determined by the subsystems that interpret those fields rather than by logic in this header itself.

## Dependencies

It directly depends on `<asm/page.h>`, `<asm/ptrace.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 71 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
