# Research: sources/llvm-project/lld/test/wasm/stub-library.s

## Purpose
This assembly LIT test covers wasm stub-library imports/exports and dependency validation. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--check-prefix=MISSING-DEP`.
- Named symbols/functions/data include `foodep1`, `foodep2`, `_start`, `memory`.
- Relevant source or checked wasm sections include `wasm:EXPORT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `MISSING-DEP`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `not`.
- Referenced companion inputs: `%p/Inputs/libstub.so`, `%p/Inputs/libstub-missing-dep.so`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld %t.o %p/Inputs/libstub.so -o %t.wasm`
- `obj2yaml %t.wasm | FileCheck %s`
- `not wasm-ld %t.o %p/Inputs/libstub-missing-dep.so -o %t.wasm 2>&1 | FileCheck --check-prefix=MISSING-DEP %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `MISSING-DEP`.
