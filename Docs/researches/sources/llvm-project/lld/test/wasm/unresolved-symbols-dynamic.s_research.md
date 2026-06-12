# Research: sources/llvm-project/lld/test/wasm/unresolved-symbols-dynamic.s

## Purpose
This assembly LIT test covers --unresolved-symbols=import-dynamic behavior for wasm imports. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 3 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--unresolved-symbols=import-dynamic`.
- Named symbols/functions/data include `get_data_addr`, `get_func_addr`, `_start`, `name`, `undef`, `__wasm_apply_data_relocs`, `undef_data`, `data_external`, `__stack_pointer`, `.data`, `data_ptr`.
- Relevant source or checked wasm sections include `.data.data_ptr`, `wasm:IMPORT`, `wasm:I32`, `wasm:CUSTOM`.
- Relocation/addressing modifiers visible include `@GOT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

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
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t-dynamic.o`
- `wasm-ld %t-dynamic.o -o %t.wasm --unresolved-symbols=import-dynamic`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
