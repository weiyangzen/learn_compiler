# Research: sources/linux/arch/mips/include/asm/isadep.h

## Purpose
Various ISA level dependent constants. Most of the following constants reflect the different layout. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
The macro surface is anchored by `KU_MASK`, `KU_USER`, `KU_KERN`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `KU_MASK`, `KU_USER`, `KU_KERN`.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types. Compile-time variation is controlled by `CONFIG_CPU_R3000`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 35 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
