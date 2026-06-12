# Research: sources/llvm-project/lld/test/ELF/wrap-weak.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-weak.s`. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-wrap`, `-readelf`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.weak`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-wrap`, `-readelf`, `--dyn-syms`.
- symbols, labels, or IR functions under test: `__wrap_foo`, `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o; ld.lld -shared -o %t.so %t.o -wrap foo; llvm-readelf --dyn-syms %t.so | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `__wrap_foo`, `_start`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Weak-symbol resolution rules across regular objects, shared objects, archives, GOT/PLT references, and garbage collection.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 3; FileCheck/expectation lines mentioning CHECK: 5.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
