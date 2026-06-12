# Research: sources/llvm-project/lld/test/ELF/wrap-extract-real.ll

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-extract-real.ll`. Source comments identify the scenario: # --wrap=xxx should trigger archive extraction for symbol xxx for references to __real_xxx. # Test when the reference to __real_foo is not in __wrap_foo. REAL: Symbol table '.symtab' contains 5 entries:. The checked contract is driven by options such as `-rf`, `-file`, `-as`, `--start-lib`, `--end-lib`, `--wrap`.

## Important APIs/Data Structures
- linker and tool options: `-rf`, `-file`, `-as`, `--start-lib`, `--end-lib`, `--wrap`, `-readelf`, `--symbols`, `--check-prefix=REAL`, `--check-prefix=WRAP_REAL`.
- symbols, labels, or IR functions under test: `@_start`, `@__real_foo`, `@__wrap_foo`, `@foo`.
- embedded split-file inputs: `_start.ll`, `_start_ref__real_foo.ll`, `wrap.ll`, `foo.ll`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-as _start.ll -o _start.o; llvm-as _start_ref__real_foo.ll -o _start_ref__real_foo.o; llvm-as wrap.ll -o wrap.o; ... (9 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- Assembly or IR execution shape is represented by labels/functions: `@_start`, `@__real_foo`, `@__wrap_foo`, `@foo`.
- FileCheck expectation groups include `REAL`, `REAL-NEXT`, `WRAP_REAL`, `WRAP_REAL-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-elf`.
- tool dependencies: `ld.lld`, `llvm-readelf`, `llvm-as`, `FileCheck`, `split-file`, `rm`, `cd`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.
- `--wrap` rewriting in symbol resolution, archive extraction, PLT/GOT references, entry handling, and shared-library interactions.

## Risks
- `--wrap` affects both undefined references and archive extraction, so regressions can appear as either wrong symbols or missing members.

## Test/Build Signals
- RUN lines: 9; FileCheck/expectation lines mentioning CHECK: 0.
- Negative-link coverage: no; disassembly inspection: no; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: no; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
