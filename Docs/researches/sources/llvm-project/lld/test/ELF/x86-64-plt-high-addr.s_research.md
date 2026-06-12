# Research: sources/llvm-project/lld/test/ELF/x86-64-plt-high-addr.s

## Purpose
This lit regression test covers x86-64 PLT/GOT layout behavior for `x86-64-plt-high-addr.s`. Source comments identify the scenario: RETPOLINE: Contents of section .got.plt:. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-soname=so`, `--image-base=0xcafe00000000`, `-objdump`, `-j`, `-z`, `--check-prefix=RETPOLINE`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/shared.s -o %t1.o; ld.lld -o %t.so -shared %t1.o -soname=so; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t2.o; ld.lld -o %t1.exe %t2.o %t.so --image-base=0xcafe00000000; ... (8 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `RETPOLINE`, `RETPOLINE-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/shared.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
