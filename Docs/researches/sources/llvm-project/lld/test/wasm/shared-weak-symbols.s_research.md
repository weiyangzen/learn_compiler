# Research: sources/llvm-project/lld/test/wasm/shared-weak-symbols.s

## Purpose
This assembly LIT test covers weak symbol resolution in wasm shared-library outputs. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`, `-d`, `-check-prefix=ASM`.
- Named symbols/functions/data include `weak_func`, `hidden_weak_func`, `call_weak`, `__wasm_call_ctors`, `name`, `memory`, `__memory_base`, `__table_base`.
- Relevant source or checked wasm sections include `wasm:IMPORT`, `wasm:I32`, `wasm:FUNCTION`, `wasm:EXPORT`, `wasm:CODE`, `wasm:CUSTOM`.
- FileCheck prefixes used: `ASM`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -shared -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump -d %t.wasm | FileCheck %s -check-prefix=ASM`
- Assertion prefixes present: `ASM`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.
