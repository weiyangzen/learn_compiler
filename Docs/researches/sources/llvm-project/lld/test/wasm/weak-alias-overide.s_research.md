# Research: sources/llvm-project/lld/test/wasm/weak-alias-overide.s

## Purpose
This assembly LIT test covers weak alias override spelling/regression behavior. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--export-dynamic`.
- Named symbols/functions/data include `alias_fn`, `_start`, `memory`, `direct_fn`, `call_direct`, `call_alias`, `call_alias_ptr`, `call_direct_ptr`, `name`, `__stack_pointer`.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:FUNCTION`, `wasm:TABLE`, `wasm:FUNCREF`, `wasm:MEMORY`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`, `wasm:ELEM`, `wasm:CODE`, `wasm:CUSTOM`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced companion inputs: `%S/Inputs/weak-alias.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %S/Inputs/weak-alias.s -o %t2.o`
- `wasm-ld --export-dynamic %t.o %t2.o -o %t.wasm`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
