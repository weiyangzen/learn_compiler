# Research: sources/llvm-project/lld/test/ELF/x86-64-reloc-pc32.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-reloc-pc32.s`. Source comments identify the scenario: # Check recompile with -fPIC error message # Check patching of negative addends RANGE: relocation R_X86_64_PC32 out of range. The checked contract includes relocation or access forms such as `R_X86_64_PC32`, `PC32`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.byte`, `.long`, `.text`, `.globl`, `.space`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-triple=x86_64`, `-defsym`, `--image-base=0`, `--section-start=.text=0x0`, `--check-prefix`, `-readelf`, `--hex-dump=.text`, `-DADDEND=ffffffff`, `-DADDEND=00000080`.
- relocation/symbol access forms: `R_X86_64_PC32`, `PC32`.
- ELF sections or synthetic sections referenced: `.data`, `.text`.
- symbols, labels, or IR functions under test: `_start`.
- embedded split-file inputs: `shared.s`, `addend.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %t/shared.s -o %t/shared.o; not ld.lld -shared %t/shared.o -o /dev/null 2>&1 | FileCheck %s; llvm-mc -filetype=obj -triple=x86_64 -defsym ADDEND=1 %t/addend.s -o %t/1.o; ... (11 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `RANGE`, `DUMP`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`, `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `split-file`, `rm`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
