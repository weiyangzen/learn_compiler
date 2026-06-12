# Research: sources/llvm-project/lld/test/ELF/wrap-no-real.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-no-real.s`. Source comments identify the scenario: READELF: 0000000000011000 0 NOTYPE GLOBAL DEFAULT ABS foo READELF: 0000000000011010 0 NOTYPE GLOBAL DEFAULT ABS __wrap_foo READELF: Hex dump of section '.got':. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-no-real.s`, `-no-real2.s`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-no-real.s`, `-no-real2.s`, `-shared`, `--soname=t3`, `-wrap`, `-objdump`, `-readelf`, `-x`, `--check-prefix=READELF`, `--implicit-check-not=__real_`, `--wrap`, `--check-prefix=CHECK2`.
- symbols, labels, or IR functions under test: `_start`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/wrap-no-real.s -o %t2.o; llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/wrap-no-real2.s -o %t3.o; ld.lld -o %t3.so -shared --soname=t3 %t3.o; ... (10 RUN lines total)`.
- Assembly or IR execution shape is represented by labels/functions: `_start`.
- FileCheck expectation groups include `READELF`, `CHECK`, `CHECK-NEXT`, `READELF-NEXT`, `CHECK2`, `CHECK2-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.
- external fixture inputs referenced: `%p/Inputs/wrap-no-real.s`, `%p/Inputs/wrap-no-real2.s`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 10; FileCheck/expectation lines mentioning CHECK: 8.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
