# Research: sources/llvm-project/lld/test/ELF/x86-64-gotpc-relax-too-far.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-gotpc-relax-too-far.s`. Source comments identify the scenario: DISASM: <_foo>: DISASM: <_start>: DISASM4: <_foo>:. The checked contract includes relocation or access forms such as `@GOTPCREL`, `GOT`, `GOTPC`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.globl`, `.type`, `.text`, `.space`.
- linker and tool options: `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-T`, `-objdump`, `--check-prefix=DISASM`, `-readelf`, `--check-prefixes=GOT`, `--check-prefixes=UNNECESSARY-GOT`, `--check-prefix=DISASM4`.
- relocation/symbol access forms: `@GOTPCREL`, `GOT`, `GOTPC`.
- ELF sections or synthetic sections referenced: `.text.foo`, `.text`, `foo`, `data`, `.got`.
- symbols, labels, or IR functions under test: `_foo`, `_start`, `foo_1`.
- embedded split-file inputs: `a.s`, `lds1`, `lds2`, `lds3`, `lds4`.

## Control Flow
- Lit drives the test through: `split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o; ld.lld -T %t/lds1 %t/a.o -o %t/bin; llvm-objdump -d %t/bin | FileCheck --check-prefix=DISASM %s; ... (12 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_foo`, `_start`, `foo_1`.
- FileCheck expectation groups include `DISASM`, `GOT`, `UNNECESSARY-GOT`, `DISASM4`, `DISASM-NEXT`, `DISASM4-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `split-file`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 12; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
