# Research: sources/llvm-project/lld/test/ELF/x86-64-reloc-pltoff64.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-reloc-pltoff64.s`. Source comments identify the scenario: # Test R_X86_64_PLTOFF64 (preemptible: L - GOT + A; non-preemptible: S - GOT + A). SEC-SHARED: .got.plt PROGBITS 00000000000033c0 0003c0 000028 # foo@plt - .got.plt = 0x12f0 - 0x33c0 = -8400. The checked contract includes relocation or access forms such as `R_X86_64_PLTOFF64`, `@PLTOFF`, `GOT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.weak`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`, `--check-prefix=SEC-SHARED`, `-objdump`, `--no-print-imm-hex`, `--no-show-raw-insn`, `--check-prefix=SHARED`, `--check-prefix=SEC-PDE`, `--check-prefix=PDE`.
- relocation/symbol access forms: `R_X86_64_PLTOFF64`, `@PLTOFF`, `GOT`, `PLT`.
- symbols, labels, or IR functions under test: `foo`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -shared -o %t.so; llvm-readelf -S %t.so | FileCheck %s --check-prefix=SEC-SHARED; llvm-objdump --no-print-imm-hex -d --no-show-raw-insn %t.so | FileCheck %s --check-prefix=SHARED; ... (7 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `SEC-SHARED`, `SHARED`, `SEC-PDE`, `PDE`, `SHARED-LABEL`, `SHARED-NEXT`, `PDE-LABEL`, `PDE-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
