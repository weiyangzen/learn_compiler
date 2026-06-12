# Research: sources/llvm-project/lld/test/wasm/weak-undefined.s

## Purpose
This assembly LIT test covers undefined weak symbols in static or regular wasm links. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 6 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-strip-all`, `--check-prefix=ERROR`.
- Named symbols/functions/data include `get_address_of_foo`, `get_address_of_global_var`, `_start`, `memory`.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:FUNCTION`, `wasm:TABLE`, `wasm:FUNCREF`, `wasm:MEMORY`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`, `wasm:CODE`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `ERROR`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `not`.
- Referenced companion inputs: `%p/Inputs/strong-refs.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -strip-all %t.o -o %t.wasm`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/strong-refs.s -o %t-strong.o`
- `not wasm-ld -strip-all %t.o %t-strong.o -o %t.wasm 2>&1 | FileCheck --check-prefix=ERROR %s`
- `not wasm-ld -strip-all %t-strong.o %t.o -o %t.wasm 2>&1 | FileCheck --check-prefix=ERROR %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `ERROR`.
