# Research: sources/llvm-project/lld/test/ELF/weak-undef-hidden.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-hidden.s`. Source comments identify the scenario: / -z dynamic-undefined-weak does not affect hidden undefined symbols. / This is usually guarded with a comparison. Don't report an error.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readobj`, `--section-data`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.weak`, `.hidden`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readobj`, `--section-data`, `-pie`, `-z`, `-undefined-weak`.
- ELF sections or synthetic sections referenced: `.data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld %t.o -o %t.so -shared; llvm-readobj -r -S --section-data %t.so | FileCheck %s; ld.lld %t.o -o %t -pie; ... (7 RUN lines total)`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 7; FileCheck/expectation lines mentioning CHECK: 18.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: yes.
- The report is based only on this source file and its embedded lit/FileCheck specification.
