# Research: sources/llvm-project/lld/test/ELF/aarch64-build-attributes-be.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-build-attributes-be.s` is a ELF lit regression test for gc, bti, pac, version behavior on aarch64, aarch64_be, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / Test that lld can read big-endian build-attributes. NOTE: Displaying notes found in: .note.gnu.property NOTE-NEXT: Owner Data size Description

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include none visible in this file; notable directives/attributes include `.note.gnu.property`; relocations named in the file include none visible in this file. The file has 29 source lines and exercises themes: gc, bti, pac, version.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=aarch64_be %s -filetype=obj -o %t.o` 2. `ld.lld %t.o --shared -o %t.so` 3. `llvm-readelf -n %t.so | FileCheck %s --check-prefix=NOTE` 4. `ld.lld %t.o -o %t` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, aarch64_be, elf.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 5 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes none visible in this file. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`.
