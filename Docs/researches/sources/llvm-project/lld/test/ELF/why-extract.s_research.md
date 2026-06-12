# Research: sources/llvm-project/lld/test/ELF/why-extract.s

## Purpose
This lit regression test covers link tracing and archive extraction diagnostics for `why-extract.s`. Source comments identify the scenario: # Nothing is extracted from an archive. The file is created with just a header. CHECK1:reference extracted symbol # Some archive members are extracted.. The checked contract includes relocation or access forms such as `R_X86_64_RELATIVE`, `RELATIVE`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-ar`, `--why-extract=why1.txt`, `--input-file=why1.txt`, `--check-prefix=CHECK1`, `--match-full-lines`, `--strict-whitespace`, `--why-extract=why2.txt`, `--input-file=why2.txt`, `--check-prefix=CHECK2`, `-f`, `--why-extract=why3.txt`, `--input-file=why3.txt`, `--check-prefix=CHECK3`.
- relocation/symbol access forms: `R_X86_64_RELATIVE`, `RELATIVE`.
- symbols, labels, or IR functions under test: `_start`, `a`, `_Z1bv`.
- embedded split-file inputs: `main.s`, `a.s`, `a_b.s`, `b.s`, `a.lds`, `err.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/main.s -o %t/main.o; llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o; llvm-mc -filetype=obj -triple=x86_64 %t/a_b.s -o %t/a_b.o; ... (26 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `a`, `_Z1bv`.
- FileCheck expectation groups include `CHECK1`, `CHECK1-NOT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK4`, `CHECK3-NEXT`, `CHECK4-NEXT`, `MANGLED`, `UNDEFINED`, `UNDEFINED_GLOB`, `ENTRY`, `SCRIPT`, `LAZY`, `ERR`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `split-file`, `rm`, `cd`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Tracing paths for input file reporting, traced symbol reporting, and archive member extraction explanations.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 26; FileCheck/expectation lines mentioning CHECK: 10.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
