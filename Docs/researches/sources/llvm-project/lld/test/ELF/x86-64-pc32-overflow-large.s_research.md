# Research: sources/llvm-project/lld/test/ELF/x86-64-pc32-overflow-large.s

## Purpose
This lit regression test covers x86-64 ELF linking behavior for `x86-64-pc32-overflow-large.s`. The checked contract includes relocation or access forms such as `R_X86_64_PC32`, `PC32`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.type`, `.section`, `.long`.
- linker and tool options: `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-T`.
- relocation/symbol access forms: `R_X86_64_PC32`, `PC32`.
- ELF sections or synthetic sections referenced: `.text`, `ldata`.
- symbols, labels, or IR functions under test: `_start`, `hello`.
- embedded split-file inputs: `a.s`, `lds`.

## Control Flow
- Lit drives the test through: `split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o; not ld.lld %t/a.o -T %t/lds -o /dev/null 2>&1 | FileCheck %s`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `hello`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `split-file`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
