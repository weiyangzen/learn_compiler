# Research: sources/llvm-project/lld/test/ELF/weak-shared-gc.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-shared-gc.s`. Source comments identify the scenario: The crt files on linux have a weak reference to __cxa_finalize. It is important that a weak undefined reference is produced. Like other weak undefined references, the shared library is not marked as. The checked contract includes relocation or access forms such as `@PLT`, `PLT`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.weak`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--as-needed`, `--gc-sections`, `-readelf`, `--dyn-syms`.
- relocation/symbol access forms: `@PLT`, `PLT`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; printf '.globl __cxa_finalize\n__cxa_finalize:' | \; llvm-mc -filetype=obj -triple=x86_64-pc-linux - -o %t2.o; ld.lld %t2.o -o %t2.so -shared; ... (6 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `CHECK-NOT`, `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 6; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
