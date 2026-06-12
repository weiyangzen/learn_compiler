# Research: sources/llvm-project/lld/test/ELF/x86-64-relax-got-abs.s

## Purpose
This lit regression test covers x86-64 PLT/GOT layout behavior for `x86-64-relax-got-abs.s`. Source comments identify the scenario: # Don't relax R_X86_64_GOTPCRELX to an absolute symbol. # In -no-pie mode, it can be relaxed, but it may not worth it.. The checked contract includes relocation or access forms such as `R_X86_64_GOTPCRELX`, `@GOTPCREL`, `GOT`, `GOTPC`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.global`, `.hidden`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-objdump`, `--no-print-imm-hex`.
- relocation/symbol access forms: `R_X86_64_GOTPCRELX`, `@GOTPCREL`, `GOT`, `GOTPC`.
- ELF sections or synthetic sections referenced: `.data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o %t.so -shared; llvm-objdump --no-print-imm-hex -d %t.so | FileCheck %s`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
