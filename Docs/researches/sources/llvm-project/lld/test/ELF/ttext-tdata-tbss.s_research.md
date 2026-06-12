# Research: sources/llvm-project/lld/test/ELF/ttext-tdata-tbss.s

## Purpose
This lit regression test covers text and segment layout option behavior for `ttext-tdata-tbss.s`. Source comments identify the scenario: # Show what regular output gives to us. # If -Ttext is smaller than the image base (which defaults to 0x200000 for -no-pie), # the headers will still be allocated, but mapped at a higher address,. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-readelf`, `-l`, `-Ttext`.

## Important APIs/Data Structures
- assembler/source directives: `.text`, `.globl`, `.section`, `.rodata`, `.quad`, `.data`, `.bss`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-readelf`, `-l`, `-Ttext`, `-Tdata`, `-Tbss`, `--noinhibit-exec`, `--check-prefix=LINK1`, `--check-prefix=USER1`, `--image-base=0`, `--check-prefix=USER2`, `-z`, `-loadable-segments`, `--check-prefix=USER3`.
- ELF sections or synthetic sections referenced: `.text`, `.rodata`, `.aw`, `.data`, `.bss`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; ld.lld %t.o -o %t1; llvm-readelf -S -l  %t1 | FileCheck %s; ld.lld -Ttext 0x0 -Tdata 0x4000 -Tbss 0x8000 %t.o --noinhibit-exec -o %t2 2>&1 | FileCheck %s --check-prefix=LINK1; ... (9 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `LINK1`, `USER1`, `LINK1-NEXT`, `USER1-NEXT`, `USER2`, `USER2-NEXT`, `USER3`, `USER3-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 9; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
