# Research: sources/llvm-project/lld/test/ELF/wrap-drop-shared-original.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-drop-shared-original.s`. Source comments identify the scenario: # If the original of a wrapped symbol becomes unreferenced after wrapping, it # should be dropped from the dynamic symbol table even if defined in a shared ORIGINAL: Symbol table '.dynsym' contains 3 entries:. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64-elf`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64-elf`, `-shared`, `-soname`, `-and-wrapped.so`, `-with-original.so`, `--as-needed`, `--wrap`, `-readelf`, `--dynamic`, `--dyn-syms`, `--check-prefix=ORIGINAL`, `-with-original-and-wrapped.so`, `--check-prefix=ORIGINAL-AND-WRAPPED`.
- symbols, labels, or IR functions under test: `foo`, `__wrap_foo`, `ref`.
- embedded split-file inputs: `original.s`, `wrapped.s`, `ref.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-elf %t/original.s -o %t/original.o; llvm-mc -filetype=obj -triple=x86_64-elf %t/wrapped.s -o %t/wrapped.o; llvm-mc -filetype=obj -triple=x86_64-elf %t/ref.s -o %t/ref.o; ... (15 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `foo`, `__wrap_foo`, `ref`.
- FileCheck expectation groups include `ORIGINAL`, `ORIGINAL-AND-WRAPPED`, `ORIGINAL-NOT`, `ORIGINAL-NEXT`, `ORIGINAL-AND-WRAPPED-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-elf`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 15; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
