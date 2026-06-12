# Research: sources/llvm-project/lld/test/ELF/Inputs/systemz-init.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/systemz-init.s` is a ELF auxiliary input object source for systemz init behavior on systemz, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. glibc < 2.39 used to align .init and .fini code at a 4-byte boundary. This file aims to recreate that behavior.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.init,"ax",@progbits`; exported or referenced symbols include none visible in this file; notable directives/attributes include none visible in this file; relocations named in the file include none visible in this file. The file has 5 source lines and exercises themes: minimal object/linker fixture behavior.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as none visible in this file are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: systemz, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `systemz, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
