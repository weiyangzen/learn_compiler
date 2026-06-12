# Research: sources/llvm-project/lld/test/wasm/undef-shared.s

## Purpose
This assembly LIT test covers undefined symbols while linking against or producing shared wasm objects. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 2 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`.
- Named symbols/functions/data include `foo`.
- Relevant source or checked wasm sections include `.data`.
- FileCheck prefixes used: `CHECK`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o`
- `not wasm-ld %t.o -o /dev/null -shared 2>&1 | FileCheck %s`
- Assertion prefixes present: `CHECK`.
