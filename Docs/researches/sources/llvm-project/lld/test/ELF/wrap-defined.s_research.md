# Research: sources/llvm-project/lld/test/ELF/wrap-defined.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-defined.s`. Source comments identify the scenario: # GNU ld does not wrap a defined symbol in an object file # https://sourceware.org/bugzilla/show_bug.cgi?id=26358 # We choose to wrap defined symbols so that LTO, non-LTO and relocatable links. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `--soname=fixed`, `--wrap`, `-objdump`.
- symbols, labels, or IR functions under test: `_start`, `bar`, `__wrap_bar`.
- embedded split-file inputs: `main.s`, `wrap.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/main.s -o %t/main.o; llvm-mc -filetype=obj -triple=x86_64 %t/wrap.s -o %t/wrap.o; ld.lld -shared --soname=fixed %t/wrap.o -o %t/wrap.so; ... (8 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `bar`, `__wrap_bar`.
- FileCheck expectation groups include `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `split-file`, `rm`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 8; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: no.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
