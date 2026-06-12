# Research: sources/llvm-project/lld/test/MachO/loh-parsing.s

## Purpose
This file is a Mach-O lld lit test for parsing LOH records while ignoring sections that should not affect optimization.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The file exercises ARM64 LOH records, ADRP/ADD/LDR instruction sequences, GOT loads, relocation relaxation, and final disassembly checks. Representative symbols: `__debug_info`, `_foo`, `__DWARF`, `__StaticInit`, `__StaticInit.`, `__TEXT`. Representative sections or Mach-O names: `__debug_info`, `__DWARF`, `__StaticInit`, `__TEXT`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `L1`, `L2`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`. Lit feature constraints include `aarch64`.

## Integration Points
This test connects Mach-O relocation parsing, ARM64 target relaxation, LOH record interpretation, and final disassembly. It is a regression guard for code-size and addressing optimizations that depend on layout-sensitive symbol distances.

## Risks
LOH checks are layout sensitive: small instruction, alignment, or target-relaxation changes can alter disassembly while preserving functional behavior.

## Test and Build Signals
The file contains 24 lines and 2 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `L1`, `L2`. It only runs when lit features match `aarch64`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
