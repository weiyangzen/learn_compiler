# Research: sources/llvm-project/lld/test/wasm/trace-symbol.s

## Purpose
This assembly LIT test covers --trace-symbol reporting for wasm symbols. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: llvm-mc, wasm-ld, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-y`, `-check-prefix=BOTH`, `-check-prefix=REVERSED`, `-trace-symbol=_start`, `-check-prefixes=JUST-START`.
- Named symbols/functions/data include `_start`.
- FileCheck prefixes used: `BOTH`, `BOTH-NEXT`, `JUST-START`, `JUST-START-NOT`, `REVERSED`, `REVERSED-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`.
- Referenced companion inputs: `%p/Inputs/ret32.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.start.o %s`
- `wasm-ld -o %t.wasm %t.start.o %t.ret32.o -y ret32 -y _start | FileCheck %s -check-prefix=BOTH`
- `wasm-ld -o %t.wasm %t.ret32.o %t.start.o -y ret32 -y _start | FileCheck %s -check-prefix=REVERSED`
- `wasm-ld -o %t.wasm %t.start.o %t.ret32.o -trace-symbol=_start | FileCheck %s -check-prefixes=JUST-START`
- Assertion prefixes present: `BOTH`, `BOTH-NEXT`, `JUST-START`, `JUST-START-NOT`, `REVERSED`, `REVERSED-NEXT`.
