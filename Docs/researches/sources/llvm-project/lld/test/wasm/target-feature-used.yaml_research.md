# Research: sources/llvm-project/lld/test/wasm/target-feature-used.yaml

## Purpose
This YAML fixture covers target feature propagation when features are used by inputs. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 11 command(s); primary tools: wasm-ld, obj2yaml, yaml2obj, FileCheck, not.
- Linker/test options exercised include `-o`, `--no-entry`, `--features=foo`, `--check-prefix`, `--features=bar`, `--no-check-features`.
- Named symbols/functions/data include `linking`, `target_features`, `bar`, `baz`, `foo`, `quux`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:CUSTOM`.
- FileCheck prefixes used: `DISALLOWED`, `DISALLOWED-NOCHECK`, `DISALLOWED-NOCHECK-NEXT`, `NONE`, `NONE-NEXT`, `SPECIFIED`, `SPECIFIED-NEXT`, `UNSPECIFIED`, `UNSPECIFIED-NOCHECK`, `UNSPECIFIED-NOCHECK-NEXT`, `USED`, `USED-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `wasm-ld`, `obj2yaml`, `yaml2obj`, `FileCheck`, `not`.
- Referenced companion inputs: `%S/Inputs/use-feature-foo.yaml`, `%S/Inputs/disallow-feature-foo.yaml`, `%S/Inputs/no-feature-foo.yaml`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `yaml2obj %s -o %t1.o`
- `wasm-ld --no-entry --features=foo,bar,baz -o - %t1.o | obj2yaml | FileCheck %s --check-prefix SPECIFIED`
- `not wasm-ld --no-entry --features=bar,baz,quux -o /dev/null %t1.o 2>&1 | FileCheck %s --check-prefix UNSPECIFIED`
- `wasm-ld --no-entry --no-check-features --features=bar,baz,quux -o - %t1.o | obj2yaml | FileCheck %s --check-prefix UNSPECIFIED-NOCHECK`
- `yaml2obj %S/Inputs/use-feature-foo.yaml -o %t.used.o`
- `wasm-ld --no-entry -o - %t1.o %t.used.o | obj2yaml | FileCheck %s --check-prefix USED`
- `yaml2obj %S/Inputs/disallow-feature-foo.yaml -o %t.disallowed.o`
- `not wasm-ld --no-entry -o /dev/null %t1.o %t.disallowed.o 2>&1 | FileCheck %s --check-prefix DISALLOWED`
- 3 additional RUN command(s) in the file.
- Assertion prefixes present: `DISALLOWED`, `DISALLOWED-NOCHECK`, `DISALLOWED-NOCHECK-NEXT`, `NONE`, `NONE-NEXT`, `SPECIFIED`, `SPECIFIED-NEXT`, `UNSPECIFIED`, `UNSPECIFIED-NOCHECK`, `UNSPECIFIED-NOCHECK-NEXT`, `USED`, `USED-NEXT`.
