# Research: sources/llvm-project/lld/test/MachO/thinlto-split-unit-start-lib.ll

## Purpose
This Mach-O lit test covers ThinLTO index-only linking, backend job control, object path naming, prefix/suffix replacement, split-unit handling, or time traces. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, opt, not, split-file, rm, cat, sed.
- Symbols/directives/data keys: entry, @_ZN1SC2Ev, @_ZN1SC1Ev, @_ZN1S1fEv, @main, @_ZTV1S, @_ZTVN10__cxxabiv117__class_type_infoE, @_ZTS1S, @_ZTI1S, target triple.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; opt --thinlto-bc --thinlto-split-lto-unit -o %t/vtable.o %t/vtable.ll; opt --thinlto-bc --thinlto-split-lto-unit -o %t/vtable_use.o %t/vtable_use.ll; %lld -lc++ --start-lib %t/vtable.o --end-lib %t/vtable_use.o -o /dev/null

## Dependencies
- Tooling: %lld, opt, not, split-file, rm, cat, sed.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- ThinLTO behavior is sensitive to index naming, summary availability, backend parallelism, and output-path mapping.

## Test/Build Signals
- Run with lit; this file has 4 RUN directive(s).
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 97 lines.
- Split-file markers: ;--- vtable.ll, ;--- vtable_use.ll.
- Command summary: rm -rf %t; split-file %s %t; opt --thinlto-bc --thinlto-split-lto-unit -o %t/vtable.o %t/vtable.ll; opt --thinlto-bc --thinlto-split-lto-unit -o %t/vtable_use.o %t/vtable_use.ll; %lld -lc++ --start-lib %t/vtable.o --end-lib %t/vtable_use.o -o /dev/null
- Representative symbols/data:
  - `entry`
  - `@_ZN1SC2Ev`
  - `@_ZN1SC1Ev`
  - `@_ZN1S1fEv`
  - `@main`
  - `@_ZTV1S`
  - `@_ZTVN10__cxxabiv117__class_type_infoE`
  - `@_ZTS1S`
  - `@_ZTI1S`
  - `target triple`
- Representative checks:
  - No local FileCheck lines were found.
