# Research: sources/llvm-project/lld/test/ELF/wrap-dynamic-undef.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-dynamic-undef.s`. Source comments identify the scenario: Test that the dynamic relocation uses foo. We used to produce a relocation with __real_foo. SYM2: Symbol table '.dynsym' contains 4 entries:. The checked contract is driven by options such as `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--soname=def`.

## Important APIs/Data Structures
- assembler/source directives: `.global`, `.globl`, `.weak`.
- linker and tool options: `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--soname=def`, `--wrap`, `-readelf`, `--dyn-syms`, `--check-prefix=SYM2`.
- symbols, labels, or IR functions under test: `_start`, `foo`.
- embedded split-file inputs: `a.s`, `def.s`, `b.s`.

## Control Flow
- Lit drives the test through: `split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o; llvm-mc -filetype=obj -triple=x86_64 %t/def.s -o %t/def.o; ld.lld %t/def.o -o %t/def.so -shared --soname=def; ... (9 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `foo`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`, `SYM2`, `SYM2-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- Undefined-symbol resolution policy, diagnostic rendering, suggestion logic, shared-library undefined handling, and option-controlled unresolved-symbol behavior.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- Undefined and weak symbols intentionally differ across executable, shared, relocatable, archive, and option-controlled links.
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 9; FileCheck/expectation lines mentioning CHECK: 3.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
