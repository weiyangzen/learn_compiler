# Research: sources/linux/arch/s390/include/asm/stackprotector.h

## Purpose

Provides the architecture hook that seeds the current task and lowcore with a fresh stack canary.

## Important APIs/Data Structures

- Key macros/constants: `_ASM_S390_STACKPROTECTOR_H`.
- Direct dependencies pulled into the interface: `<linux/sched.h>`, `<asm/current.h>`, `<asm/lowcore.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/sched.h>`, `<asm/current.h>`, `<asm/lowcore.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 16 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
