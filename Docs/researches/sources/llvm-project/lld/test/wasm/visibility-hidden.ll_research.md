# Research: sources/llvm-project/lld/test/wasm/visibility-hidden.ll

## Purpose
This LLVM IR test covers hidden visibility lowering in wasm symbols and exports. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 8 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-ar, rm, llc.
- Linker/test options exercised include `-filetype=obj`, `-o`, `-triple=wasm32-unknown-unknown`, `-f`, `--export-dynamic`, `-check-prefix=NO-DEFAULT`.
- Named symbols/functions/data include `objectHidden`, `objectDefault`, `_start`, `archiveHidden`, `archiveDefault`, `memory`, `__stack_pointer`, `entry`.
- Relevant source or checked wasm sections include `wasm:EXPORT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `NO-DEFAULT`, `NO-DEFAULT-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-ar`, `rm`, `llc`.
- Referenced companion inputs: `%p/Inputs/hidden.s`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llc -filetype=obj -o %t.o %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hidden.s -o %t2.o`
- `rm -f %t2.a`
- `llvm-ar rcs %t2.a %t2.o`
- `wasm-ld --export-dynamic %t.o %t2.a -o %t.wasm`
- `obj2yaml %t.wasm | FileCheck %s`
- `wasm-ld %t.o %t2.a -o %t.nodef.wasm`
- `obj2yaml %t.nodef.wasm | FileCheck %s -check-prefix=NO-DEFAULT`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `NO-DEFAULT`, `NO-DEFAULT-NEXT`.
