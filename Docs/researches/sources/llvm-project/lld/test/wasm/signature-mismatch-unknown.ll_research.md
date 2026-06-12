# Research: sources/llvm-project/lld/test/wasm/signature-mismatch-unknown.ll

## Purpose
This LLVM IR test covers signature mismatch diagnostics when one side has an unknown or indirect signature. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 7 command(s); primary tools: llvm-mc, wasm-ld, llc.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--fatal-warnings`, `--export=call_ret32`.
- Named symbols/functions/data include `ptr`, `_start`, `ret32`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `llc`.
- Referenced companion inputs: `%p/Inputs/ret32.s`, `%p/Inputs/call-ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o`
- `llc -filetype=obj %s -o %t.main.o`
- `wasm-ld --fatal-warnings -o %t.wasm %t.ret32.o %t.main.o`
- `wasm-ld --fatal-warnings -o %t.wasm %t.main.o %t.ret32.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/call-ret32.s -o %t.call-ret32.o`
- `wasm-ld --export=call_ret32 --fatal-warnings -o %t.wasm %t.main.o %t.call-ret32.o %t.ret32.o`
- `wasm-ld --export=call_ret32 --fatal-warnings -o %t.wasm %t.call-ret32.o %t.main.o %t.ret32.o`
