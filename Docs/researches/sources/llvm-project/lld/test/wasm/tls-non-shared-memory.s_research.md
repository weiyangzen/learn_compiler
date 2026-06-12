# Research: sources/llvm-project/lld/test/wasm/tls-non-shared-memory.s

## Purpose
This assembly LIT test covers full TLS relocation and initialization behavior without shared memory. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 10 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--no-gc-sections`, `--no-entry`, `--disassemble-symbols=get_tls1`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefixes`, `-shared`, `--check-prefixes=SHARED`, `-pie` and additional flags.
- Named symbols/functions/data include `get_tls1`, `get_tls1_got`, `no_tls`, `tls1`, `memory`, `__memory_base`.
- Relevant source or checked wasm sections include `.data.no_tls`, `.tdata.tls1`, `.custom_section.target_features`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`, `wasm:DATA`, `wasm:CUSTOM`, `wasm:IMPORT`.
- Relocation/addressing modifiers visible include `@TLSREL`, `@GOT@TLS`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`, `EXT-CONST`, `EXT-CONST-NEXT`, `PIC`, `PIC-NEXT`, `PIE`, `PIE-NEXT`, `SHARED`, `SHARED-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `llvm-objdump`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches shared-memory/TLS feature gating, synthesized TLS symbols, memory initialization, or atomics/bulk-memory feature propagation.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Relocation modifier behavior can regress at the assembly syntax, object relocation, or linked-output layer.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld --no-gc-sections --no-entry -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump --disassemble-symbols=get_tls1 --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck %s --check-prefixes DIS`
- `wasm-ld -shared -o %t.so %t.o`
- `obj2yaml %t.so | FileCheck %s --check-prefixes=SHARED,PIC`
- `wasm-ld --no-gc-sections --no-entry -pie -o %t-pie.wasm %t.o`
- `obj2yaml %t-pie.wasm | FileCheck %s --check-prefixes=PIE,PIC`
- 2 additional RUN command(s) in the file.
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-EMPTY`, `DIS-NEXT`, `EXT-CONST`, `EXT-CONST-NEXT`, `PIC`, `PIC-NEXT`, `PIE`, `PIE-NEXT`, `SHARED` plus more.
