# Research: sources/llvm-project/lld/test/ELF/systemz-init-padding.s

## Purpose
This lit regression test covers SystemZ ELF linking behavior for `systemz-init-padding.s`. Source comments identify the scenario: glibc < 2.39 used to align .init and .fini code at a 4-byte boundary. When that happens, the linker must not pad the code with invalid instructions, e.g. null bytes.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-init.s`, `-init.o`, `-dynamic-linker`.

## Important APIs/Data Structures
- assembler/source directives: `.section`, `.text`, `.globl`, `.p2align`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=s390x-unknown-linux`, `-init.s`, `-init.o`, `-dynamic-linker`, `-objdump`, `--no-show-raw-insn`, `-j`.
- ELF sections or synthetic sections referenced: `.init`, `.text`.
- symbols, labels, or IR functions under test: `startup`, `main`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=s390x-unknown-linux %p/Inputs/systemz-init.s -o systemz-init.o; llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o; ld.lld -dynamic-linker /lib/ld64.so.1 %t.o systemz-init.o -o %t; llvm-objdump -d --no-show-raw-insn -j .init %t | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `startup`, `main`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `systemz`.
- target triples used: `s390x-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/systemz-init.s`.

## Integration Points
- SystemZ target code in lld/ELF, including relocation expression classification, GOT/PLT entry synthesis, IFUNC handling, and TLS relaxation where applicable.

## Risks
- The main risk is changing linker layout, metadata, or diagnostics without updating the lit expectations that define this behavior.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 4.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
