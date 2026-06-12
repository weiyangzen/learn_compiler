# Research: sources/llvm-project/lld/test/wasm/relocatable.ll

## Purpose
This LLVM IR test covers wasm-ld relocatable output, symbol tables, imports, and relocation sections. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llc.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-r`, `--allow-undefined`, `--export-table`.
- Named symbols/functions/data include `data_import`, `func_addr1`, `func_addr2`, `func_addr3`, `data_addr1`, `data_comdat`, `llvm.used`, `my_func`, `func_comdat`, `_start`, `foo_import`, `bar_import` and more.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:IMPORT`, `wasm:FUNCREF`, `wasm:FUNCTION`, `wasm:MEMORY`, `wasm:ELEM`, `wasm:DATACOUNT`, `wasm:CODE`, `wasm:R_WASM_MEMORY_ADDR_SLEB`, `wasm:R_WASM_FUNCTION_INDEX_LEB`, `wasm:DATA`, `wasm:R_WASM_TABLE_INDEX_I32` and more.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `SHARED-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llc`.
- Referenced companion inputs: `%p/Inputs/hello.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hello.s -o %t.hello.o`
- `llc -filetype=obj %s -o %t.o`
- `wasm-ld -r -o %t2.o %t.hello.o %t.o`
- `obj2yaml %t2.o | FileCheck %s`
- `wasm-ld --allow-undefined -o %t.wasm %t2.o --export-table`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `SHARED-NEXT`.
