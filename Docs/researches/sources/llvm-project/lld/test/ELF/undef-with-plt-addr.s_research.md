# Research: sources/llvm-project/lld/test/ELF/undef-with-plt-addr.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef-with-plt-addr.s`. Source comments identify the scenario: Test that -z nocopyreloc doesn't prevent the plt hack. Test that set_data has an address in the .plt, but foo is not. The checked contract includes relocation or access forms such as `R_X86_64_64`, `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.data`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-with-plt-addr.s`, `-shared`, `-soname=so`, `-readobj`, `--symbols`, `-z`.
- relocation/symbol access forms: `R_X86_64_64`, `R_X86_64_JUMP_SLOT`, `JUMP_SLOT`.
- ELF sections or synthetic sections referenced: `.data`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=x86_64-unknown-linux %p/Inputs/undef-with-plt-addr.s -o %t2.o; ld.lld %t2.o -o %t2.so -shared -soname=so; ld.lld %t.o %t2.so -o %t3; ... (6 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/undef-with-plt-addr.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 27.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
