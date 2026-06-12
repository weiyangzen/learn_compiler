# Research: sources/llvm-project/lld/test/wasm/start-lib.s

## Purpose
This assembly LIT test covers --start-lib/--end-lib archive-like lazy object grouping. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 13 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--no-gc-sections`, `--check-prefix=TEST1`, `-u`, `--start-lib`, `--check-prefix=TEST2`, `--check-prefix=TEST3`, `-check-prefix=NESTED-LIB`, `--end-lib`, `-check-prefix=END`.
- Named symbols/functions/data include `_start`, `foo`, `bar`.
- FileCheck prefixes used: `END`, `NESTED-LIB`, `TEST1`, `TEST2`, `TEST2-NOT`, `TEST3`, `TEST3-NOT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `not`.
- Referenced companion inputs: `%p/Inputs/start-lib1.s`, `%p/Inputs/start-lib2.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t1.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown \`
- `%p/Inputs/start-lib1.s -o %t2.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown \`
- `%p/Inputs/start-lib2.s -o %t3.o`
- `wasm-ld --no-gc-sections -o %t3 %t1.o %t2.o %t3.o`
- `obj2yaml %t3 | FileCheck --check-prefix=TEST1 %s`
- `wasm-ld --no-gc-sections -o %t3 %t1.o -u bar --start-lib %t2.o %t3.o`
- 5 additional RUN command(s) in the file.
- Assertion prefixes present: `END`, `NESTED-LIB`, `TEST1`, `TEST2`, `TEST2-NOT`, `TEST3`, `TEST3-NOT`.
