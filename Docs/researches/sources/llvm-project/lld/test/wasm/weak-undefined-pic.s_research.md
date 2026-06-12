# Research: sources/llvm-project/lld/test/wasm/weak-undefined-pic.s

## Purpose
This assembly LIT test covers undefined weak symbols under PIC/dynamic linking. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 7 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--unresolved-symbols=ignore-all`, `-pie`, `--check-prefix=IMPORT`.
- Named symbols/functions/data include `get_foo_addr`, `_start`, `name`, `__stack_pointer`, `__memory_base`, `__table_base`, `foo`.
- Relevant source or checked wasm sections include `wasm:IMPORT`, `wasm:GLOBAL`, `wasm:I32`, `wasm:CUSTOM`.
- Relocation/addressing modifiers visible include `@GOT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `IMPORT`, `IMPORT-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld %t.o -o %t1.wasm`
- `obj2yaml %t1.wasm | FileCheck %s`
- `wasm-ld --unresolved-symbols=ignore-all %t.o -o %t2.wasm`
- `obj2yaml %t2.wasm | FileCheck %s`
- `wasm-ld -pie %t.o -o %t3.wasm`
- `obj2yaml %t3.wasm | FileCheck %s --check-prefix=IMPORT`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `IMPORT`, `IMPORT-NEXT`.
