# Research: sources/llvm-project/lld/test/ELF/text-section-prefix.s

## Purpose
This lit regression test covers text and segment layout option behavior for `text-section-prefix.s`. Source comments identify the scenario: # -z keep-text-section-prefix separates text sections with prefix .text.hot, # .text.unknown, .text.unlikely, .text.startup, or .text.exit, in the absence # of a SECTIONS command.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-readelf`, `--check-prefix=NOKEEP`, `-z`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.section`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-readelf`, `--check-prefix=NOKEEP`, `-z`, `-text-section-prefix`, `--check-prefix=KEEP`, `-T`, `--check-prefix=SCRIPT`.
- ELF sections or synthetic sections referenced: `.text.f`, `.text.hot.f_hot`, `.text.unknown.f_unknown`, `.text.split.f_split`, `.text.startup.f_startup`, `.text.exit.f_exit`, `.text.unlikely.f_unlikely`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld %t.o -o %t1; llvm-readelf -S %t1 | FileCheck --check-prefix=NOKEEP %s; ld.lld -z nokeep-text-section-prefix %t.o -o %t2; ... (10 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `NOKEEP`, `KEEP`, `KEEP-NEXT`, `NOKEEP-NOT`, `SCRIPT`, `SCRIPT-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 10; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
