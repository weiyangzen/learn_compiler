# Research: sources/llvm-project/lld/test/wasm/shared-needed.s

## Purpose
This assembly LIT test covers dylink Needed entries for shared-library dependencies. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 7 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, not.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`, `-check-prefix=SO1`, `--check-prefix=ERROR`, `-check-prefix=SO2`.
- Named symbols/functions/data include `foo`, `data`, `dylink.0`.
- Relevant source or checked wasm sections include `.data`, `wasm:CUSTOM`, `wasm:TYPE`.
- FileCheck prefixes used: `ERROR`, `SO1`, `SO1-NEXT`, `SO2`, `SO2-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `not`.
- Referenced companion inputs: `%p/Inputs/ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o`
- `wasm-ld -shared -o %t.ret32.so %t.ret32.o`
- `obj2yaml %t.ret32.so | FileCheck %s -check-prefix=SO1`
- `not wasm-ld -shared -o %t.so %t.o 2>&1 | FileCheck %s --check-prefix=ERROR`
- `wasm-ld -shared -o %t.so %t.o %t.ret32.so`
- `obj2yaml %t.so | FileCheck %s -check-prefix=SO2`
- Assertion prefixes present: `ERROR`, `SO1`, `SO1-NEXT`, `SO2`, `SO2-NEXT`.
