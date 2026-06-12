# Research: sources/llvm-project/lld/test/ELF/x86-64-reloc-range.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-reloc-range.s`. The checked contract includes relocation or access forms such as `R_X86_64_PC32`, `PC32`.

## Important APIs/Data Structures
- assembler/source directives: `.hidden`, `.bss`, `.zero`.
- linker and tool options: `-mc`, `-triple`, `-pc-linux`, `-filetype=obj`, `-shared`, `-DPREFIX=error`, `--noinhibit-exec`, `-DPREFIX=warning`.
- relocation/symbol access forms: `R_X86_64_PC32`, `PC32`.
- ELF sections or synthetic sections referenced: `.bss`.
- symbols, labels, or IR functions under test: `foo`.

## Control Flow
- Lit drives the test through: `llvm-mc %s -o %t.o -triple x86_64-pc-linux -filetype=obj; not ld.lld %t.o -o /dev/null -shared 2>&1 | FileCheck %s -DPREFIX=error; ld.lld --noinhibit-exec -shared %t.o -o %t 2>&1 | FileCheck %s -DPREFIX=warning; ls %t`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `CHECK`, `CHECK-NOT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
