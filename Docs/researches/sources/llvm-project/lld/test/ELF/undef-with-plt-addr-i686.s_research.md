# Research: sources/llvm-project/lld/test/ELF/undef-with-plt-addr-i686.s

## Purpose
This lit regression test covers undefined-symbol policy and diagnostics for `undef-with-plt-addr-i686.s`. Source comments identify the scenario: Test that set_data has an address in the .plt. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=i686-unknown-linux`, `-with-plt-addr.s`, `-shared`, `-soname=t2.so`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=i686-unknown-linux`, `-with-plt-addr.s`, `-shared`, `-soname=t2.so`, `-readobj`, `--symbols`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=i686-unknown-linux %s -o %t.o; llvm-mc -filetype=obj -triple=i686-unknown-linux %p/Inputs/undef-with-plt-addr.s -o %t2.o; ld.lld %t2.o -o %t2.so -shared -soname=t2.so; ld.lld %t.o %t2.so -o %t3; ... (5 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `i686-unknown-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/undef-with-plt-addr.s`.

## Integration Points
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.

## Risks
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 5; FileCheck/expectation lines mentioning CHECK: 9.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
