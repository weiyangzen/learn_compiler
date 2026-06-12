# Research: sources/llvm-project/lld/test/ELF/x86-64-reloc-size.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-reloc-size.s`. Source comments identify the scenario: NORELOC: Relocations [ DATA: section '.data': DATA: section 'nonalloc':. The checked contract includes relocation or access forms such as `R_X86_64_SIZE32`, `R_X86_64_SIZE64`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.global`, `.hidden`, `.type`, `.size`, `.zero`, `.quad`, `.section`, `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-readobj`, `--check-prefix=NORELOC`, `-readelf`, `-x`, `--check-prefix=DATA`, `-objdump`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--check-prefix=DISASM`, `-shared`, `--check-prefix=RELOC2`, `--check-prefix=DATA2`, `--check-prefix=DISASM2`.
- relocation/symbol access forms: `R_X86_64_SIZE32`, `R_X86_64_SIZE64`.
- ELF sections or synthetic sections referenced: `.data`, `test`, `nonalloc`.
- symbols, labels, or IR functions under test: `foo`, `foohidden`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ld.lld %t.o -o %t; llvm-readobj -r %t | FileCheck --check-prefix=NORELOC %s; llvm-readelf -x .data -x nonalloc %t | FileCheck --check-prefix=DATA %s; ... (9 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `foohidden`, `_start`.
- FileCheck expectation groups include `NORELOC`, `DATA`, `DISASM`, `RELOC2`, `DATA2`, `DISASM2`, `NORELOC-NEXT`, `DATA-NEXT`, `DISASM-NEXT`, `RELOC2-NEXT`, `DATA2-NEXT`, `DISASM2-NEXT`, `R_X86_64_SIZE64`, `R_X86_64_SIZE32`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 9; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
