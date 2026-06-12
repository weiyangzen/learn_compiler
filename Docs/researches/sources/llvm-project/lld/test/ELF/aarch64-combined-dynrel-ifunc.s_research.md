# Research: sources/llvm-project/lld/test/ELF/aarch64-combined-dynrel-ifunc.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-combined-dynrel-ifunc.s` is a ELF lit regression test for relocation, reloc, got, plt behavior on aarch64, arm, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. The linker script above combines the .rela.dyn and .rela.plt into a single table. ELF is clear that the DT_PLTRELSZ should match the subset of relocations that is associated with the PLT. It is less clear about what

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `indirect`, `bar`, `_start`, `main`; notable directives/attributes include `.globl indirect`, `.type indirect,@gnu_indirect_function`, `.globl bar // from Inputs/shared.s`, `.globl _start`, `.type _start,@function`; relocations named in the file include none visible in this file. The file has 52 source lines and exercises themes: relocation, reloc, got, plt, ifunc.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %p/Inputs/shared.s -o %t-lib.o` 2. `llvm-mc -filetype=obj -triple=aarch64-linux-gnu %s -o %t.o` 3. `ld.lld %t-lib.o --shared -o %t.so` 4. `echo "SECTIONS { \` Instruction/control-transfer cues visible in the source include `indirect`, `bar`, `x8`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `ld.lld`, `echo`, `llvm-readobj`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, arm, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 9 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `ld.lld`, `echo`, `llvm-readobj`, `FileCheck`.
