# Research: sources/llvm-project/lld/test/wasm/pic-static.s

## Purpose
This assembly LIT test covers linking position-independent WebAssembly objects into a static output and internalizing GOT entries as fixed globals. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--allow-undefined`, `--export-all`.
- Named symbols/functions/data include `getaddr_external`, `getaddr_missing_function`, `getaddr_hidden`, `getaddr_missing_float`, `hidden_func`, `_start`, `global_float`, `hidden_float`, `ret32_ptr`, `__stack_pointer`, `__memory_base`, `__table_base` and more.
- Relevant source or checked wasm sections include `.data.global_float`, `.data.hidden_float`, `.data.ret32_ptr`, `wasm:GLOBAL`, `wasm:I32`.
- Relocation/addressing modifiers visible include `@GOT`, `@TBREL`, `@MBREL`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced companion inputs: `%p/Inputs/ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o`
- `wasm-ld --allow-undefined --export-all -o %t.wasm %t.o %t.ret32.o`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
