# Research: sources/llvm-project/lld/test/wasm/shared-lazy.s

## Purpose
This assembly LIT test covers lazy archive extraction while building wasm shared libraries. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 15 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-ar, rm, split-file.
- Linker/test options exercised include `-rf`, `-filetype=obj`, `-triple=wasm32-unknown-emscripten`, `-o`, `-shared`, `--check-prefix=CHECK2`.
- Named symbols/functions/data include `x1`, `x2`, `d`, `__wasm_call_ctors`.
- Relevant source or checked wasm sections include `.data.x1`, `.data.x2`, `.data.d`, `wasm:IMPORT`, `wasm:I32`, `wasm:EXPORT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `CHECK2`, `CHECK2-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-ar`, `rm`, `split-file`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `rm -rf %t && split-file %s %t && cd %t`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-emscripten a.s -o a.o`
- `wasm-ld a.o -shared -o a.so`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-emscripten b.s -o b.o`
- `wasm-ld b.o -shared -o b.so`
- `llvm-ar rc a.a a.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-emscripten ref.s -o ref.o`
- `wasm-ld a.a b.so ref.o -shared -o 1.so`
- 7 additional RUN command(s) in the file.
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `CHECK2`, `CHECK2-NEXT`.
