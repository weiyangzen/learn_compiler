# Research: sources/llvm-project/lld/test/wasm/target-feature-none.yaml

## Purpose
This YAML fixture covers behavior when target feature metadata is absent or empty. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: wasm-ld, obj2yaml, yaml2obj, FileCheck.
- Linker/test options exercised include `-o`, `--no-entry`, `--check-prefix`, `--features=`, `--features=foo`.
- Named symbols/functions/data include `linking`, `target_features`, `bar`, `baz`, `foo`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:CUSTOM`.
- FileCheck prefixes used: `EMPTY`, `EMPTY-NOT`, `SPECIFIED`, `SPECIFIED-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `wasm-ld`, `obj2yaml`, `yaml2obj`, `FileCheck`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `yaml2obj %s -o %t1.o`
- `wasm-ld --no-entry -o - %t1.o | obj2yaml | FileCheck %s --check-prefix EMPTY`
- `wasm-ld --no-entry --features= -o - %t1.o | obj2yaml | FileCheck %s --check-prefix EMPTY`
- `wasm-ld --no-entry --features=foo,bar,baz -o - %t1.o | obj2yaml | FileCheck %s --check-prefix SPECIFIED`
- Assertion prefixes present: `EMPTY`, `EMPTY-NOT`, `SPECIFIED`, `SPECIFIED-NEXT`.
