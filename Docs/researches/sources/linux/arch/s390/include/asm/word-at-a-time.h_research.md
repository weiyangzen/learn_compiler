# Research: sources/linux/arch/s390/include/asm/word-at-a-time.h

## Purpose

Implements s390 word-at-a-time zero-byte detection and safe aligned-word loading helpers for string scanning.

## Important APIs/Data Structures

- Primary data structures: `struct word_at_a_time`.
- Key macros/constants: `_ASM_WORD_AT_A_TIME_H`, `WORD_AT_A_TIME_CONSTANTS`.
- Direct dependencies pulled into the interface: `<linux/bitops.h>`, `<linux/wordpart.h>`, `<asm/asm-extable.h>`, `<asm/bitsperlong.h>`.

## Control Flow

Most runtime behavior is embedded in inline helpers. Callers enter through small wrappers, the helpers manipulate registers or lowcore-backed state with inline assembly/atomic operations, and the result is returned immediately to a higher-level scheduler, locking, timekeeping, or memory-access path.

## Dependencies

It directly depends on `<linux/bitops.h>`, `<linux/wordpart.h>`, `<asm/asm-extable.h>`, `<asm/bitsperlong.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 65 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
