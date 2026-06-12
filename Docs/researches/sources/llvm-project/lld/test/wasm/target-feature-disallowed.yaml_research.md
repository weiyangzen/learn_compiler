# Research: sources/llvm-project/lld/test/wasm/target-feature-disallowed.yaml

## Purpose
This YAML fixture covers target feature validation when object metadata marks a feature as disallowed. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 9 command(s); primary tools: wasm-ld, obj2yaml, yaml2obj, FileCheck.
- Linker/test options exercised include `-o`, `--no-entry`, `--features=foo`, `--check-prefix`, `--features=bar`.
- Named symbols/functions/data include `linking`, `target_features`, `bar`, `baz`, `foo`, `quux`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:CUSTOM`.
- FileCheck prefixes used: `DISALLOWED`, `DISALLOWED-NEXT`, `NONE`, `NONE-NEXT`, `SPECIFIED`, `SPECIFIED-NEXT`, `UNSPECIFIED`, `UNSPECIFIED-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `wasm-ld`, `obj2yaml`, `yaml2obj`, `FileCheck`.
- Referenced companion inputs: `%S/Inputs/disallow-feature-foo.yaml`, `%S/Inputs/no-feature-foo.yaml`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `yaml2obj %s -o %t1.o`
- `wasm-ld --no-entry --features=foo,bar,baz -o %t.specified.wasm %t1.o`
- `obj2yaml %t.specified.wasm | FileCheck %s --check-prefix SPECIFIED`
- `wasm-ld --no-entry --features=bar,baz,quux -o %t.unspecified.wasm %t1.o`
- `obj2yaml %t.unspecified.wasm | FileCheck %s --check-prefix UNSPECIFIED`
- `yaml2obj %S/Inputs/disallow-feature-foo.yaml -o %t.disallowed.o`
- `wasm-ld --no-entry -o - %t1.o %t.disallowed.o | obj2yaml | FileCheck %s --check-prefix DISALLOWED`
- `yaml2obj %S/Inputs/no-feature-foo.yaml -o %t.none.o`
- 1 additional RUN command(s) in the file.
- Assertion prefixes present: `DISALLOWED`, `DISALLOWED-NEXT`, `NONE`, `NONE-NEXT`, `SPECIFIED`, `SPECIFIED-NEXT`, `UNSPECIFIED`, `UNSPECIFIED-NEXT`.
