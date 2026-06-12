# Research: sources/linux/arch/s390/include/asm/string.h

## Purpose

Publishes s390 overrides for common string and memory primitives, mixing compiler-builtins, extern implementations, and small inline helpers.

## Important APIs/Data Structures

- Key macros/constants: `_S390_STRING_H_`, `__HAVE_ARCH_MEMCPY`, `__HAVE_ARCH_MEMMOVE`, `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCHR`, `__HAVE_ARCH_MEMCMP`, `__HAVE_ARCH_MEMSCAN`, `__HAVE_ARCH_STRCAT`, ....
- Callable helpers or declarations: `memcmp`, `strcmp`.
- Direct dependencies pulled into the interface: `<linux/types.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 196 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
