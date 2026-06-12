# Research: sources/linux/arch/mips/include/asm/linkage.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
The macro surface is anchored by `cond_syscall`, `SYSCALL_ALIAS`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `cond_syscall`, `SYSCALL_ALIAS`.

## Dependencies
Direct dependencies are `asm/asm.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked.

## Test/Build Signals
The header is 13 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.
