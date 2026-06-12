# Research: sources/llvm-project/lld/test/wasm/unsupported-pic-relocations64.s

## Purpose
This assembly LIT test covers unsupported PIC relocation diagnostics for wasm64. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 12 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm64-unknown-unknown`, `-o`, `-mwasm64`, `-shared`, `--unresolved-symbols=report-all`, `--warn-unresolved-symbols`, `--unresolved-symbols=ignore-all`, `--unresolved-symbols=import-dynamic`, `-r`.
- Named symbols/functions/data include `_start`, `use_undefined_function`, `use_undefined_data`.
- Relocation/addressing modifiers visible include `@TBREL`, `@MBREL`.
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
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm64-unknown-unknown -o %t.o %s`
- `not wasm-ld -mwasm64 -shared %t.o -o /dev/null 2>&1 | \`
- `FileCheck %s`
- `not wasm-ld -mwasm64 -shared %t.o -o /dev/null  --unresolved-symbols=report-all 2>&1 | \`
- `FileCheck %s`
- `not wasm-ld -mwasm64 -shared %t.o -o /dev/null  --warn-unresolved-symbols 2>&1 | \`
- `FileCheck %s`
- `not wasm-ld -mwasm64 -shared %t.o -o /dev/null  --unresolved-symbols=ignore-all 2>&1 | \`
- 4 additional RUN command(s) in the file.
- Assertion prefixes present: `CHECK`.
