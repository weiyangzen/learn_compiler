# Research: sources/llvm-project/lld/test/ELF/aarch64-build-attributes-err.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-build-attributes-err.s` is a ELF lit regression test for gc, bti, pac, version behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. ERR: GNU properties and build attributes have conflicting AArch64 PAuth data ERR-NEXT: GNU properties and build attributes have conflicting AArch64 PAuth data

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".note.gnu.property", "a"`; exported or referenced symbols include none visible in this file; notable directives/attributes include `.note.gnu.property`, `.section ".note.gnu.property"`; relocations named in the file include none visible in this file. The file has 35 source lines and exercises themes: gc, bti, pac, version.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=aarch64 %s -filetype=obj -o %t.o` 2. `not ld.lld %t.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`, `not`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 2 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
