# Research: sources/llvm-project/lld/test/wasm/threads.s

## Purpose
This assembly LIT test covers threading-related wasm-ld options, shared memory, and feature checks. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 7 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32`, `-o`, `--no-entry`, `--threads=1`, `--threads=2`, `--threads=all`, `-DN=all`, `--threads=0`, `-DN=0`, `--threads=-1`, `-DN=-1`.
- FileCheck prefixes used: `CHECK`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`, `not`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches shared-memory/TLS feature gating, synthesized TLS symbols, memory initialization, or atomics/bulk-memory feature propagation.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32 %s -o %t.o`
- `wasm-ld --no-entry %t.o -o /dev/null`
- `wasm-ld --no-entry --threads=1 %t.o -o /dev/null`
- `wasm-ld --no-entry --threads=2 %t.o -o /dev/null`
- `not wasm-ld --threads=all %t.o -o /dev/null 2>&1 | FileCheck %s -DN=all`
- `not wasm-ld --threads=0 %t.o -o /dev/null 2>&1 | FileCheck %s -DN=0`
- `not wasm-ld --threads=-1 %t.o -o /dev/null 2>&1 | FileCheck %s -DN=-1`
- Assertion prefixes present: `CHECK`.
