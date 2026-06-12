# Research: sources/llvm-project/lld/test/wasm/symbol-type-mismatch.s

## Purpose
This assembly LIT test covers diagnostics for symbols seen with incompatible wasm kinds. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 3 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`.
- FileCheck prefixes used: `CHECK`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`.
- Referenced companion inputs: `%p/Inputs/ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o`
- `not wasm-ld -o %t.wasm %t.o %t.ret32.o 2>&1 | FileCheck %s`
- Assertion prefixes present: `CHECK`.
