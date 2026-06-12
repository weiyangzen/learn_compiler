# Research: sources/llvm-project/lld/test/ELF/sysv-hash-no-rosegment.s

## Purpose
This lit regression test covers SYSV hash table layout for `sysv-hash-no-rosegment.s`. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--no-rosegment`, `-readobj`, `--hash-table`.
- relocation/symbol access forms: `@PLT`, `PLT`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld -shared --no-rosegment -o %t %t.o; llvm-readobj --hash-table %t | FileCheck %s`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 6.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
