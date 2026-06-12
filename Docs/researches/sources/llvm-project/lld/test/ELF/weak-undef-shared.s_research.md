# Research: sources/llvm-project/lld/test/ELF/weak-undef-shared.s

## Purpose
This lit regression test covers weak symbol resolution behavior for `weak-undef-shared.s`. Source comments identify the scenario: # If the first undefined reference is weak, the binding changes to # STB_WEAK. # The binding remains STB_WEAK if there is no STB_GLOBAL undefined reference.. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`, `--dyn-syms`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-readelf`, `--dyn-syms`, `--check-prefix=WEAK`, `--check-prefix=GLOBAL`.
- symbols, labels, or IR functions under test: `foo`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld -shared %t.o -o %t.so; echo '.data; .weak foo; .quad foo' | llvm-mc -filetype=obj -triple=x86_64 - -o %t1.o; echo '.data; .quad foo' | llvm-mc -filetype=obj -triple=x86_64 - -o %t2.o; ... (21 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `foo`.
- FileCheck expectation groups include `WEAK`, `GLOBAL`.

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
- RUN lines: 21; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
