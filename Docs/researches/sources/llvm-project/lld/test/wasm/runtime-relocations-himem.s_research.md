# Research: sources/llvm-project/lld/test/wasm/runtime-relocations-himem.s

## Purpose
This assembly LIT test covers runtime relocation emission when memory addresses are placed high in linear memory. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 3 command(s); primary tools: llvm-mc, wasm-ld, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--global-base=2147483648`, `--unresolved-symbols=import-dynamic`, `-no-gc-sections`, `--shared-memory`, `--no-entry`, `-d`, `--no-show-raw-insn`, `--no-leading-addr`.
- Named symbols/functions/data include `tls_sym`, `data_sym`, `_start`.
- Relevant source or checked wasm sections include `tls_sec`, `data_sec`, `.custom_section.target_features`.
- Relocation/addressing modifiers visible include `@TLSREL`.
- FileCheck prefixes used: `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `XUN`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `FileCheck`, `llvm-objdump`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld --global-base=2147483648 --unresolved-symbols=import-dynamic -no-gc-sections --shared-memory --no-entry -o %t.wasm %t.o`
- `llvm-objdump -d --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck %s --`
- Assertion prefixes present: `CHECK`, `CHECK-EMPTY`, `CHECK-NEXT`, `XUN`.
