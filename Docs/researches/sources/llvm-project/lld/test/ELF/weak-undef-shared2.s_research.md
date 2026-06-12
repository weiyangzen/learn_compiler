# Research: sources/llvm-project/lld/test/ELF/weak-undef-shared2.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-shared2.s`. Source comments identify the scenario: # The undefined reference is STB_GLOBAL in %t.o while STB_WEAK in %t2.so. # Check the binding of the result is STB_GLOBAL.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`, `--dyn-syms`.

## Important APIs/Data Structures
- assembler/source directives: `.data`, `.quad`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`, `--dyn-syms`.
- ELF sections or synthetic sections referenced: `.data`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; echo '.globl f; f:' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o; echo '.weak f; .data; .quad f' | llvm-mc -filetype=obj -triple=x86_64 - -o %t2.o; ld.lld -shared %t1.o -o %t1.so; ... (11 RUN lines total)`.
- FileCheck expectation groups include `CHECK`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.

## Risks
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.

## Test/Build Signals
- RUN lines: 11; FileCheck/expectation lines mentioning CHECK: 1.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
