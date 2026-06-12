# Research: sources/llvm-project/lld/test/MachO/thinlto-obj-path.ll

## Purpose
This Mach-O lit test covers ThinLTO index-only linking, backend job control, object path naming, prefix/suffix replacement, split-unit handling, or time traces. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, opt, llvm-nm, llvm-readobj, FileCheck, not, split-file, rm, mkdir.
- Symbols/directives/data keys: entry, @g, @f, target triple.
- FileCheck/check prefixes: CHECK, NM.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; opt -module-summary %t/f.ll -o %t1.o; opt -module-summary %t/g.ll -o %t2.o; rm -rf %t4; ... (14 RUN directives total)

## Dependencies
- Tooling: %lld, opt, llvm-nm, llvm-readobj, FileCheck, not, split-file, rm, mkdir.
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
- Run with lit; this file has 14 RUN directive(s).
- FileCheck evidence: 2 representative local check line(s), prefixes CHECK, NM.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 47 lines.
- Split-file markers: ;--- f.ll, ;--- g.ll.
- Command summary: rm -rf %t; split-file %s %t; opt -module-summary %t/f.ll -o %t1.o; opt -module-summary %t/g.ll -o %t2.o; rm -rf %t4; ... (14 RUN directives total)
- Representative symbols/data:
  - `entry`
  - `@g`
  - `@f`
  - `target triple`
- Representative checks:
  - `NM: no symbols`
  - `CHECK: Format: Mach-O 64-bit x86-64`
