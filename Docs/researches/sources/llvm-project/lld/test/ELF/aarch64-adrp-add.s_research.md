# Research: sources/llvm-project/lld/test/ELF/aarch64-adrp-add.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-adrp-add.s` is a ELF lit regression test for aarch64 adrp add behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. OUT-OF-RANGE: adrp x30 OUT-OF-RANGE-NEXT: add x30, x30 IN-RANGE-LOW: nop

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text 0x100ffc: { *(.text) }`, `.text 0x100ffd: { *(.text) }`, `.text 0x1000: { *(.text) }`, `.text`; exported or referenced symbols include `x`, `_start`; notable directives/attributes include `.global _start`; relocations named in the file include none visible in this file. The file has 107 source lines and exercises themes: minimal object/linker fixture behavior.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t` 2. `llvm-mc -filetype=obj -triple=aarch64 %t/a.s -o %t/a.o` 3. `ld.lld %t/a.o -T %t/out-of-adr-range-low.t -o %t/a-low` 4. `llvm-objdump --no-show-raw-insn -d %t/a-low | FileCheck %s --check-prefix=OUT-OF-RANGE` Instruction/control-transfer cues visible in the source include `x30`, `x1`, `x15`, `x2`, `x3`, `+`, `pair`.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 12 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
