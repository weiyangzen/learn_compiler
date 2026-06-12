# Research: sources/llvm-project/lld/test/wasm/stub-library-archive.s

## Purpose
This assembly LIT test covers stub-library symbol resolution when stub files are provided through archives. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 7 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-ar, rm, split-file.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-f`.
- Named symbols/functions/data include `_start`, `bazdep`, `foodep1`, `foodep2`, `memory`.
- Relevant source or checked wasm sections include `wasm:EXPORT`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-ar`, `rm`, `split-file`.
- Referenced companion inputs: `%p/Inputs/libstub.so`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `split-file %s %t`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %t/main.s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/foodeps.o %t/foodeps.s`
- `rm -f %t/libfoodeps.a`
- `llvm-ar rcs %t/libfoodeps.a %t/foodeps.o`
- `wasm-ld %t.o %p/Inputs/libstub.so %t/libfoodeps.a -o %t.wasm`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
