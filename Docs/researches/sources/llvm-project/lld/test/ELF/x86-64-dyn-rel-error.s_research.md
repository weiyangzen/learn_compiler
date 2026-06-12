# Research: sources/llvm-project/lld/test/ELF/x86-64-dyn-rel-error.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-dyn-rel-error.s`. Source comments identify the scenario: WARN: relocation R_X86_64_32 cannot be used against symbol 'zed'; recompile with -fPIC WARN: relocation R_X86_64_PC32 cannot be used against symbol 'zed'; recompile with -fPIC. The checked contract includes relocation or access forms such as `R_X86_64_32`, `R_X86_64_PC32`, `R_X86_64_64`, `PC32`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.type`, `.data`, `.long`, `.rodata`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--threads=1`, `-pie`, `--noinhibit-exec`, `--check-prefix=WARN`, `--export-dynamic`, `--unresolved-symbols=ignore-all`.
- relocation/symbol access forms: `R_X86_64_32`, `R_X86_64_PC32`, `R_X86_64_64`, `PC32`.
- ELF sections or synthetic sections referenced: `.data`, `.rodata`.
- symbols, labels, or IR functions under test: `_start`, `main`, `data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64 %p/Inputs/shared.s -o %t2.o; ld.lld %t2.o -shared -o %t2.so --threads=1; not ld.lld -pie %t.o %t2.so -o /dev/null --threads=1 2>&1 | FileCheck %s; ... (7 RUN lines total)`.
- At least one command is intentionally negative and must fail with the checked diagnostic output.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `main`, `data`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK-NOT`, `WARN`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- external fixture inputs referenced: `%p/Inputs/shared.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Diagnostic wording, exit status, and stderr/stdout routing are part of the regression contract.
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 12.
- Negative-link coverage: yes; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
