# Research: sources/llvm-project/lld/test/wasm/undefined.ll

## Purpose
This LLVM IR test covers undefined function/global/data handling across wasm-ld policies. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 6 command(s); primary tools: wasm-ld, FileCheck, not, llc.
- Linker/test options exercised include `-filetype=obj`, `-o`, `--allow-undefined`, `--undefined=baz`, `--allow-undefined-file=`, `--export=xxx`.
- Named symbols/functions/data include `bar`, `llvm.used`, `_start`, `foo`, `entry`.
- FileCheck prefixes used: `CHECK`, `CHECK-NOT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `wasm-ld`, `FileCheck`, `not`, `llc`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llc -filetype=obj %s -o %t.o`
- `wasm-ld --allow-undefined -o %t.wasm %t.o`
- `not wasm-ld --undefined=baz -o %t.wasm %t.o 2>&1 | FileCheck %s`
- `echo 'foo' > %t.txt`
- `wasm-ld --allow-undefined-file=%t.txt -o %t.wasm %t.o`
- `wasm-ld --allow-undefined --export=xxx -o %t.wasm %t.o`
- Assertion prefixes present: `CHECK`, `CHECK-NOT`.
