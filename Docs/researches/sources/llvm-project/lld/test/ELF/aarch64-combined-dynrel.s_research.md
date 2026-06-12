# Research: sources/llvm-project/lld/test/ELF/aarch64-combined-dynrel.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-combined-dynrel.s` is a ELF lit regression test for relocation, reloc, got, plt behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. The linker script above combines the .rela.dyn and .rela.plt into a single table. ELF is clear that the DT_PLTRELSZ should match the subset of relocations that is associated with the PLT. It is less clear about what

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `func`, `foo`, `_start`; notable directives/attributes include `.globl func`, `.type func, %function`, `.globl foo`, `.type foo, %object`, `.globl _start`, `.type _start, %function`; relocations named in the file include none visible in this file. The file has 42 source lines and exercises themes: relocation, reloc, got, plt.

## Control Flow
 The main lit flow is: 1. `llvm-mc --triple=aarch64-linux-gnu -filetype=obj -o %t.o %s` 2. `echo "SECTIONS { \` 3. `.text : { *(.text) } \` 4. `.rela.dyn : { *(.rela.dyn) *(.rela.plt) } \` Instruction/control-transfer cues visible in the source include `func`, `x8`.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `echo`, `ld.lld`, `llvm-readobj`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 7 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `llvm-mc`, `echo`, `ld.lld`, `llvm-readobj`, `FileCheck`.
