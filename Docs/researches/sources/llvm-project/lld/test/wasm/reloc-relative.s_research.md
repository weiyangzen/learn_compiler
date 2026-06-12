# Research: sources/llvm-project/lld/test/wasm/reloc-relative.s

## Purpose
This assembly LIT test covers relative relocations and memory/table base arithmetic in WebAssembly output. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--no-entry`, `--no-gc-sections`, `--allow-undefined`, `-fatal-warnings`.
- Named symbols/functions/data include `foo`, `bar`, `fizz`, `far`, `internal_x_seg_pad`, `internal_x_seg`, `foo_addend`, `bar_addend`, `fizz_addend`.
- Relevant source or checked wasm sections include `.x_sec`, `.foo`, `.bar`, `.fizz`, `.far`, `wasm:DATA`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Referenced companion inputs: `%p/Inputs/hello.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hello.s -o %t.hello32.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o`
- `wasm-ld --no-entry --no-gc-sections --allow-undefined -fatal-warnings -o %t.wasm %t.o %t.hello32.o`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
