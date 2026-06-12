# Research: sources/llvm-project/lld/test/ELF/x86-64-dyn-rel-error5.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-dyn-rel-error5.s`. Source comments identify the scenario: # Check we don't create dynamic relocations in a writable section, # if the number of bits is smaller than the wordsize.. The checked contract includes relocation or access forms such as `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.hidden`, `.data`, `.byte`, `.short`, `.long`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-pie`, `-shared`.
- relocation/symbol access forms: `R_X86_64_8`, `R_X86_64_16`, `R_X86_64_32`.
- ELF sections or synthetic sections referenced: `.data`.
- symbols, labels, or IR functions under test: `local`, `hidden`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; not ld.lld -pie %t.o -o /dev/null 2>&1 | FileCheck %s; not ld.lld -shared %t.o -o /dev/null 2>&1 | FileCheck %s`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `local`, `hidden`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 6.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
