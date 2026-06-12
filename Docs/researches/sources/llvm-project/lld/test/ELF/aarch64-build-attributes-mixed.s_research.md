# Research: sources/llvm-project/lld/test/ELF/aarch64-build-attributes-mixed.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-build-attributes-mixed.s` is a ELF lit regression test for gc, bti, pac, version behavior on aarch64, arm, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / This test verifies merging of AArch64 build attributes and GNU property notes. / Three object files are combined: one with build attributes (PAuth information, BTI, PAC, GCS), / and two with GNU property notes encoding the same feature bits.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".note.gnu.property", "a"`, `.note.gnu.property, "a"`; exported or referenced symbols include `begin`, `end`, `begin2`, `end2`; notable directives/attributes include `.note.gnu.property`, `.section ".note.gnu.property"`, `.section .note.gnu.property`; relocations named in the file include none visible in this file. The file has 67 source lines and exercises themes: gc, bti, pac, version.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t && cd %t` 2. `llvm-mc -triple=aarch64 -filetype=obj %s -o %t11.o` 3. `llvm-mc -triple=aarch64 -filetype=obj merged-property.s -o %t12.o` 4. `llvm-mc -triple=aarch64 -filetype=obj merged-property2.s -o %t13.o` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, arm, elf; FileCheck prefixes: `CHECK`, `CHECK-NOT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 6 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NOT`. The visible tools are `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`.
