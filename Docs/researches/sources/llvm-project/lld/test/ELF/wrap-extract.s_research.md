# Research: sources/llvm-project/lld/test/ELF/wrap-extract.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-extract.s`. Source comments identify the scenario: # --wrap may trigger archive extraction. Test that local symbols are initialized.. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--start-lib`.

## Important APIs/Data Structures
- assembler/source directives: `.globl`, `.global`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--start-lib`, `--end-lib`, `--wrap`.
- symbols, labels, or IR functions under test: `_start`, `__wrap_pthread_create`.
- embedded split-file inputs: `a.s`, `b.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t; llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o; llvm-mc -filetype=obj -triple=x86_64 %t/b.s -o %t/b.o; ld.lld %t/a.o --start-lib %t/b.o --end-lib -o %t/a --wrap pthread_create -o /dev/null`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `_start`, `__wrap_pthread_create`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `split-file`, `rm`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: no.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
