# Research: sources/llvm-project/lld/test/MachO/thinlto-prefix-replace.ll

## Purpose
This Mach-O lit test covers ThinLTO index-only linking, backend job control, object path naming, prefix/suffix replacement, split-unit handling, or time traces. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, opt, FileCheck, not, rm, mkdir.
- Symbols/directives/data keys: entry, @f, target triple.
- FileCheck/check prefixes: ERR.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: mkdir -p %t/oldpath; opt -module-summary %s -o %t/oldpath/thinlto_prefix_replace.o; rm -f %t/newpath/thinlto_prefix_replace.o.thinlto.bc; %lld --thinlto-index-only --thinlto-prefix-replace="%t/oldpath/;%t/newpath/" -dylib %t/oldpath/thinlto_prefix_replace.o -o %t/thinlto_prefix_replace; ... (7 RUN directives total)

## Dependencies
- Tooling: %lld, opt, FileCheck, not, rm, mkdir.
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
- Run with lit; this file has 7 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes ERR.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 25 lines.
- Command summary: mkdir -p %t/oldpath; opt -module-summary %s -o %t/oldpath/thinlto_prefix_replace.o; rm -f %t/newpath/thinlto_prefix_replace.o.thinlto.bc; %lld --thinlto-index-only --thinlto-prefix-replace="%t/oldpath/;%t/newpath/" -dylib %t/oldpath/thinlto_prefix_replace.o -o %t/thinlto_prefix_replace; ... (7 RUN directives total)
- Representative symbols/data:
  - `entry`
  - `@f`
  - `target triple`
- Representative checks:
  - `ERR: --thinlto-prefix-replace= expects 'old;new' format, but got abc:def`
