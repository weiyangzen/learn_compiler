# Research: sources/llvm-project/lld/test/wasm/table-base.s

## Purpose
This assembly LIT test covers table-base allocation and indirect-function-table offsets. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--export=__table_base`, `-check-prefix=CHECK-DEFAULT`, `--table-base=100`, `-check-prefix=CHECK-100`.
- Named symbols/functions/data include `_start`, `__table_base`.
- Relevant source or checked wasm sections include `wasm:TABLE`, `wasm:FUNCREF`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`.
- FileCheck prefixes used: `CHECK-100`, `CHECK-100-NEXT`, `CHECK-DEFAULT`, `CHECK-DEFAULT-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o`
- `wasm-ld --export=__table_base -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s  -check-prefix=CHECK-DEFAULT`
- `wasm-ld --table-base=100 --export=__table_base -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s  -check-prefix=CHECK-100`
- Assertion prefixes present: `CHECK-100`, `CHECK-100-NEXT`, `CHECK-DEFAULT`, `CHECK-DEFAULT-NEXT`.
