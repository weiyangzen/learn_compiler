# Research: sources/llvm-project/lld/test/ELF/x86-64-feature-cet.s

## Purpose
This lit regression test covers x86-64 ELF linking behavior for `x86-64-feature-cet.s`. Source comments identify the scenario: CET: Properties: x86 feature: IBT, SHSTK NOCET: Section Headers WARN: {{.*}}.o: -z force-ibt: file does not have GNU_PROPERTY_X86_FEATURE_1_IBT property. The checked contract includes relocation or access forms such as `GOT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.long`, `.asciz`, `.text`, `.globl`, `.type`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-64-cet1.s`, `-64-cet2.s`, `-64-cet3.s`, `-64-cet4.s`, `-e`, `-readelf`, `-n`, `--check-prefix=CET`, `--match-full-lines`, `--check-prefix=NOCET`, `-z`, `-ibt`, `--check-prefix=WARN`, `-report=something`, `--check-prefix=REPORT_INVALID`.
- relocation/symbol access forms: `GOT`, `PLT`.
- ELF sections or synthetic sections referenced: `".note.gnu.property"`, `.text`.
- symbols, labels, or IR functions under test: `func1`, `ifunc`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/x86-64-cet1.s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/x86-64-cet2.s -o %t2.o; llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/x86-64-cet3.s -o %t3.o; ... (33 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `func1`, `ifunc`.
- FileCheck expectation groups include `CET`, `NOCET`, `NOCET-NOT`, `WARN`, `REPORT_INVALID`, `REPORT_INVALID-EMPTY`, `REPORT_FORCE`, `REPORT_FORCE-EMPTY`, `CET_REPORT_WARN`, `CET_REPORT_WARN-EMPTY`, `CET_REPORT_ERROR`, `CET_REPORT_ERROR-EMPTY`, `NOSHSTK`, `GOTPLT`, `DISASM`, `GOTPLT-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, `not`.
- external fixture inputs referenced: `%p/Inputs/x86-64-cet1.s`, `%p/Inputs/x86-64-cet2.s`, `%p/Inputs/x86-64-cet3.s`, `%p/Inputs/x86-64-cet4.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.

## Test/Build Signals
- RUN lines: 33; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: yes; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
