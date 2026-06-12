# Research: sources/llvm-project/lld/test/ELF/aarch64-adrp-ldr-got.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-adrp-ldr-got.s` is a ELF lit regression test for relocation, reloc, got behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. # Symbol 'x' is nonpreemptible, the relaxation should be applied. # This test verifies the encoding when the register x1 is used. CHECK-NEXT: add x1, x1

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text 0x200100: { *(.text) }`, `.text 0x2000: { *(.text) }`, `.text 0x100002000: { *(.text) }`, `.text`; exported or referenced symbols include `x`, `_start`, `L`; notable directives/attributes include `.hidden x`, `.global _start`; relocations named in the file include none visible in this file. The file has 132 source lines and exercises themes: relocation, reloc, got.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t` 2. `llvm-mc -filetype=obj -triple=aarch64 %t/a.s -o %t/a.o` 3. `llvm-mc -filetype=obj -triple=aarch64 %t/unpaired.s -o %t/unpaired.o` 4. `llvm-mc -filetype=obj -triple=aarch64 %t/lone-ldr.s -o %t/lone-ldr.o` Instruction/control-transfer cues visible in the source include `.s`, `.o`, `x1`, `x2`, `x3`, `x4`, `x6`, `range.`, `x0`, `|`.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 12 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
