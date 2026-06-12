# Research: sources/llvm-project/lld/test/wasm/tag-section.ll

## Purpose
This LLVM IR test covers exception tag section preservation and linking. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 13 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llc.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-wasm-enable-eh`, `-exception-model=wasm`, `-mattr=`, `--export-all`, `--check-prefix=NOPIC`, `--check-prefix=NOPIC-EXPORT-ALL`, `-relocation-model=pic`, `--import-undefined`, `--unresolved-symbols=import-dynamic` and additional flags.
- Named symbols/functions/data include `_start`, `foo`, `bar`, `__cpp_exception`.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:TAG`, `wasm:GLOBAL`, `wasm:EXPORT`, `wasm:IMPORT`.
- FileCheck prefixes used: `NOPIC`, `NOPIC-EXPORT-ALL`, `NOPIC-NEXT`, `PIC`, `PIC-NEXT`, `PIC-NOT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llc`.
- Referenced companion inputs: `%p/Inputs/tags.s`, `%p/Inputs/tag-section1.ll`, `%p/Inputs/tag-section2.ll`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t_tags.o %p/Inputs/tags.s`
- `llc -filetype=obj -wasm-enable-eh -exception-model=wasm -mattr=+exception-handling %p/Inputs/tag-section1.ll -o %t1.o`
- `llc -filetype=obj -wasm-enable-eh -exception-model=wasm -mattr=+exception-handling %p/Inputs/tag-section2.ll -o %t2.o`
- `llc -filetype=obj -wasm-enable-eh -exception-model=wasm -mattr=+exception-handling %s -o %t.o`
- `wasm-ld -o %t.wasm %t.o %t1.o %t2.o %t_tags.o`
- `wasm-ld --export-all -o %t-export-all.wasm %t.o %t1.o %t2.o %t_tags.o`
- `obj2yaml %t.wasm | FileCheck %s --check-prefix=NOPIC`
- `obj2yaml %t-export-all.wasm | FileCheck %s --check-prefix=NOPIC-EXPORT-ALL`
- 5 additional RUN command(s) in the file.
- Assertion prefixes present: `NOPIC`, `NOPIC-EXPORT-ALL`, `NOPIC-NEXT`, `PIC`, `PIC-NEXT`, `PIC-NOT`.
