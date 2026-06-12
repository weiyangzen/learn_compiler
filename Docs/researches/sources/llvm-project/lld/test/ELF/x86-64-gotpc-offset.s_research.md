# Research: sources/llvm-project/lld/test/ELF/x86-64-gotpc-offset.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-gotpc-offset.s`. Source comments identify the scenario: # movl foo@GOTPCREL(%rip), %eax # The instruction has an offset (addend!=-4). It is incorrect to relax movl to leal. # movl foo@GOTPCREL+4(%rip), %eax. The checked contract includes relocation or access forms such as `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `@GOTPCREL`, `GOT`, `GOTPC`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-objdump`.
- relocation/symbol access forms: `R_X86_64_GOTPCRELX`, `R_X86_64_REX_GOTPCRELX`, `@GOTPCREL`, `GOT`, `GOTPC`.
- symbols, labels, or IR functions under test: `foo`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o %t; llvm-objdump -s -d %t | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 5.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
