# Research: sources/llvm-project/lld/test/ELF/aarch64-build-attributes-malformed.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-build-attributes-malformed.s` is a ELF lit regression test for gc, bti, pac, version behavior on aarch64, arm, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.ARM.attributes,"",%0x70000003`; exported or referenced symbols include none visible in this file; notable directives/attributes include none visible in this file; relocations named in the file include none visible in this file. The file has 18 source lines and exercises themes: gc, bti, pac, version.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=aarch64 -filetype=obj %s -o %t.o` 2. `ld.lld %t.o -o /dev/null 2>&1 | FileCheck %s` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, arm, elf; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 2 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`. The visible tools are `llvm-mc`, `ld.lld`, `FileCheck`.
