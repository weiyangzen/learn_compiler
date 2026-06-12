# Research: sources/llvm-project/lld/test/wasm/undefined-weak-call.s

## Purpose
This assembly LIT test covers calls through undefined weak functions and generated trap/zero behavior. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--entry=callWeakFuncs`, `--print-gc-sections`, `-check-prefix=CHECK-GC`.
- Named symbols/functions/data include `callWeakFuncs`, `memory`, `name`, `__stack_pointer`.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:FUNCTION`, `wasm:TABLE`, `wasm:FUNCREF`, `wasm:MEMORY`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`, `wasm:CODE`, `wasm:CUSTOM`.
- FileCheck prefixes used: `CHECK`, `CHECK-GC`, `CHECK-NEXT`.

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

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld --entry=callWeakFuncs --print-gc-sections %t.o \`
- `-o %t.wasm 2>&1 | FileCheck -check-prefix=CHECK-GC %s`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-GC`, `CHECK-NEXT`.
