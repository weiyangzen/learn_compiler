# Research: sources/linux/arch/mips/include/asm/eva.h

## Purpose
EVA functions for generic code. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
The header surface is almost entirely declarative and compile-time driven.

## Control Flow
This is a pure declaration layer with no executable control flow of its own.

## Dependencies
Direct dependencies are `kernel-entry-init.h`. Compile-time variation is controlled by `CONFIG_EVA`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 43 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
