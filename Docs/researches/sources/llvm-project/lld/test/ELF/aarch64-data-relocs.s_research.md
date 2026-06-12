# Research: sources/llvm-project/lld/test/ELF/aarch64-data-relocs.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-data-relocs.s` is a ELF lit regression test for reloc, R_AARCH64_ABS64, R_AARCH64_PREL64 behavior on aarch64, aarch64_be, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. S = 0x100, A = 0x24 S + A = 0x124 LE-NEXT: 210120 24010000 00000000

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.R_AARCH64_ABS64, "ax",@progbits`, `.R_AARCH64_PREL64, "ax",@progbits`; exported or referenced symbols include `_start`; notable directives/attributes include `.globl _start`; relocations named in the file include `R_AARCH64_ABS64`, `R_AARCH64_PREL64`. The file has 29 source lines and exercises themes: reloc, R_AARCH64_ABS64, R_AARCH64_PREL64.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64 %s -o %t.o` 2. `llvm-mc -filetype=obj -triple=aarch64 %S/Inputs/abs256.s -o %t256.o` 3. `ld.lld %t.o %t256.o -o %t` 4. `llvm-objdump -s %t | FileCheck %s --check-prefixes=CHECK,LE` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, aarch64_be, elf; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 8 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`. The visible tools are `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
