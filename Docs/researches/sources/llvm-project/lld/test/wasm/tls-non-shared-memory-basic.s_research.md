# Research: sources/llvm-project/lld/test/wasm/tls-non-shared-memory-basic.s

## Purpose
This assembly LIT test covers basic TLS lowering without shared memory. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 5 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--no-gc-sections`, `--no-entry`, `-shared`, `--check-prefix=PIC`.
- Named symbols/functions/data include `tls1`, `memory`, `__memory_base`.
- Relevant source or checked wasm sections include `.tdata.tls1`, `.custom_section.target_features`, `wasm:DATA`, `wasm:CUSTOM`, `wasm:IMPORT`, `wasm:I32`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `PIC`, `PIC-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches shared-memory/TLS feature gating, synthesized TLS symbols, memory initialization, or atomics/bulk-memory feature propagation.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld --no-gc-sections --no-entry -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `wasm-ld -shared -o %t.so %t.o`
- `obj2yaml %t.so | FileCheck %s --check-prefix=PIC`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `PIC`, `PIC-NEXT`.
