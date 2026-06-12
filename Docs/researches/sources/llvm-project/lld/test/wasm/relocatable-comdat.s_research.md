# Research: sources/llvm-project/lld/test/wasm/relocatable-comdat.s

## Purpose
This assembly LIT test covers relocatable linking of COMDAT groups and retention of group metadata. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-triple=wasm32`, `-filetype=obj`, `-o`, `--relocatable`.
- Named symbols/functions/data include `_start`, `.data.foo`, `foo`.
- Relevant source or checked wasm sections include `.data.foo`, `wasm:DATA`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced companion inputs: `%p/Inputs/comdat-data.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -triple=wasm32 -filetype=obj %p/Inputs/comdat-data.s -o %t1.o`
- `llvm-mc -triple=wasm32 -filetype=obj %s -o %t.o`
- `wasm-ld --relocatable -o %t.wasm %t.o %t1.o`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
