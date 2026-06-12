# Research: sources/llvm-project/lld/test/MachO/thinlto-index-only.ll

## Purpose
This Mach-O lit test covers ThinLTO index-only linking, backend job control, object path naming, prefix/suffix replacement, split-unit handling, or time traces. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-as, opt, llvm-nm, FileCheck, not, split-file, rm, grep.
- Symbols/directives/data keys: entry, @g, @f, target triple.
- FileCheck/check prefixes: BACKEND1, BACKEND1-NEXT, BACKEND2, BACKEND2-NEXT, NM.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-as %t/f.ll -o %t/1.o; llvm-as %t/g.ll -o %t/2.o; %lld --thinlto-index-only -dylib %t/1.o %t/2.o -o %t/3; ... (41 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-as, opt, llvm-nm, FileCheck, not, split-file, rm, grep.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- ThinLTO behavior is sensitive to index naming, summary availability, backend parallelism, and output-path mapping.

## Test/Build Signals
- Run with lit; this file has 41 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes BACKEND1, BACKEND1-NEXT, BACKEND2, BACKEND2-NEXT, NM.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 120 lines.
- Split-file markers: ;--- f.ll, ;--- g.ll, ;--- empty.ll.
- Command summary: rm -rf %t; split-file %s %t; llvm-as %t/f.ll -o %t/1.o; llvm-as %t/g.ll -o %t/2.o; %lld --thinlto-index-only -dylib %t/1.o %t/2.o -o %t/3; ... (41 RUN directives total)
- Representative symbols/data:
  - `entry`
  - `@g`
  - `@f`
  - `target triple`
- Representative checks:
  - `NM: T _f`
  - `BACKEND1: <MODULE_STRTAB_BLOCK`
  - `BACKEND1-NEXT: <ENTRY {{.*}} record string = '[[P1]]'`
  - `BACKEND1-NEXT: <ENTRY {{.*}} record string = '[[P2]]'`
  - `BACKEND1-NEXT: </MODULE_STRTAB_BLOCK`
  - `BACKEND1: <GLOBALVAL_SUMMARY_BLOCK`
