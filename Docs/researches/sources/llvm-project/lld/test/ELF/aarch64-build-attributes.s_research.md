# Research: sources/llvm-project/lld/test/ELF/aarch64-build-attributes.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-build-attributes.s` is a ELF lit regression test for gc, bti, pac, version behavior on aarch64, arm, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / This test merges three object files with AArch64 build attributes. / All contain identical PAuth ABI info (platform/version), which must be preserved. / Only BTI is common across all three in the AND feature set, so the merged output

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include none visible in this file; notable directives/attributes include `.note.gnu.property`; relocations named in the file include none visible in this file. The file has 50 source lines and exercises themes: gc, bti, pac, version.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t && cd %t` 2. `llvm-mc -triple=aarch64 -filetype=obj %s -o 1.o` 3. `llvm-mc -triple=aarch64 -filetype=obj pauth-bti-gcs.s -o 2.o` 4. `llvm-mc -triple=aarch64 -filetype=obj pauth-bti-pac.s -o 3.o` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, arm, elf; FileCheck prefixes: `CHECK`, `CHECK-NOT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 6 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NOT`. The visible tools are `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`.
