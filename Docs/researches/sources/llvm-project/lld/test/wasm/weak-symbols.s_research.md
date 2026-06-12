# Research: sources/llvm-project/lld/test/wasm/weak-symbols.s

## Purpose
This assembly LIT test covers weak definitions/references in wasm symbol tables. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--export-dynamic`.
- Named symbols/functions/data include `_start`, `memory`, `weakFn`, `exportWeak1`, `weakGlobal`, `exportWeak2`, `name`, `__stack_pointer`, `.data`.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:FUNCTION`, `wasm:TABLE`, `wasm:FUNCREF`, `wasm:MEMORY`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`, `wasm:ELEM`, `wasm:CODE`, `wasm:DATA`, `wasm:CUSTOM`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced companion inputs: `%p/Inputs/weak-symbol1.s`, `%p/Inputs/weak-symbol2.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/weak-symbol1.s -o %t1.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/weak-symbol2.s -o %t2.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o`
- `wasm-ld --export-dynamic -o %t.wasm %t.o %t1.o %t2.o`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
