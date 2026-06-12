# Research: sources/llvm-project/lld/test/ELF/wrap-extract-real.s

## Purpose
This lit regression test covers linker --wrap symbol interposition behavior for `wrap-extract-real.s`. Source comments identify the scenario: # --wrap=xxx should trigger archive extraction for symbol xxx for references to __real_xxx. # Test when the reference to __real_foo is not in __wrap_foo. REAL: Symbol table '.symtab' contains 4 entries:. The checked contract is driven by options such as `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--start-lib`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-rf`, `-file`, `-mc`, `-filetype=obj`, `-triple=x86_64`, `--start-lib`, `--end-lib`, `--wrap`, `-readelf`, `--symbols`, `--check-prefix=REAL`, `--check-prefix=WRAP_REAL`.
- embedded split-file inputs: `_start.s`, `ref__real_foo.s`, `wrap.s`, `foo.s`.

## Control Flow
- Lit drives the test through: `rm -rf %t && split-file %s %t && cd %t; llvm-mc -filetype=obj -triple=x86_64 _start.s -o _start.o; llvm-mc -filetype=obj -triple=x86_64 ref__real_foo.s -o ref__real_foo.o; llvm-mc -filetype=obj -triple=x86_64 wrap.s -o wrap.o; ... (9 RUN lines total)`.
- The test materializes embedded split-file inputs before assembling, linking, or checking them.
- FileCheck expectation groups include `REAL`, `REAL-NEXT`, `WRAP_REAL`, `WRAP_REAL-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `split-file`, `rm`, `cd`.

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
