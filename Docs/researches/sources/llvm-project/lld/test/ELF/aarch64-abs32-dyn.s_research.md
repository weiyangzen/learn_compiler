# Research: sources/llvm-project/lld/test/ELF/aarch64-abs32-dyn.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-abs32-dyn.s` is a ELF lit regression test for relocation, reloc, R_AARCH64_RELATIVE, R_AARCH64_ABS32 behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. # Test we don't create R_AARCH64_RELATIVE.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.data`; exported or referenced symbols include `hidden`; notable directives/attributes include `.globl hidden`, `.hidden hidden`; relocations named in the file include `R_AARCH64_RELATIVE`, `R_AARCH64_ABS32`. The file has 14 source lines and exercises themes: relocation, reloc, R_AARCH64_RELATIVE, R_AARCH64_ABS32.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `not ld.lld -shared %t.o -o /dev/null 2>&1 | FileCheck %s` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 2 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
