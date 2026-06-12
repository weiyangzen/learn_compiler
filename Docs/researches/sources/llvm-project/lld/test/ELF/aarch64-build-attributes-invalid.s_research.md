# Research: sources/llvm-project/lld/test/ELF/aarch64-build-attributes-invalid.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-build-attributes-invalid.s` is a ELF lit regression test for version behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / According to the BuildAttributes specification Build Attributes / A (TagPlatform, TagSchema)of (0, 1) maps to an explicit PAuth property / of platform = 0, version = 0 ('Invalid').

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include none visible in this file; notable directives/attributes include `.note.gnu.property`; relocations named in the file include none visible in this file. The file has 18 source lines and exercises themes: version.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=aarch64 -filetype=obj %s -o %t.o` 2. `ld.lld -r %t.o -o %t.invalid.o` 3. `llvm-readelf -n %t.invalid.o | FileCheck %s` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 3 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`.
