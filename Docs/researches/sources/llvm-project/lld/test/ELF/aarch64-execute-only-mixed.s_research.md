# Research: sources/llvm-project/lld/test/ELF/aarch64-execute-only-mixed.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-execute-only-mixed.s` is a ELF lit regression test for execute-only behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-XO: PHDR CHECK-XO-NEXT: LOAD CHECK-XO-NEXT: LOAD 0x000120 0x0000000000210120 0x0000000000210120 0x00000c 0x00000c E 0x10000

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text,"axy",@progbits,unique,0`, `.foo,"axy",@progbits,unique,0`, `.foo,"ax",@progbits,unique,0`; exported or referenced symbols include `_start`, `foo`; notable directives/attributes include `.global _start`, `.global foo`; relocations named in the file include none visible in this file. The file has 55 source lines and exercises themes: execute-only.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t && cd %t` 2. `llvm-mc -filetype=obj -triple=aarch64 start.s -o start.o` 3. `llvm-mc -filetype=obj -triple=aarch64 xo.s -o xo.o` 4. `llvm-mc -filetype=obj -triple=aarch64 rx.s -o rx.o` Instruction/control-transfer cues visible in the source include `foo`.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK-XO`, `CHECK-XO-NEXT`, `CHECK-MERGED`, `CHECK-MERGED-NEXT`, `CHECK-SEPARATE`, `CHECK-SEPARATE-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 12 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK-XO`, `CHECK-XO-NEXT`, `CHECK-MERGED`, `CHECK-MERGED-NEXT`, `CHECK-SEPARATE`, `CHECK-SEPARATE-NEXT`. The visible tools are `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`.
