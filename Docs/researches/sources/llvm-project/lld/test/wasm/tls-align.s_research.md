# Research: sources/llvm-project/lld/test/wasm/tls-align.s

## Purpose
This assembly LIT test covers TLS alignment symbol calculation and layout constraints. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 3 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-no-gc-sections`, `--shared-memory`, `--max-memory=131072`, `--no-entry`.
- Named symbols/functions/data include `tls1_addr`, `tls2_addr`, `tls_align`, `no_tls`, `tls1`, `tls2`.
- Relevant source or checked wasm sections include `.bss.no_tls`, `.tdata.tls1`, `.tdata.tls2`, `.custom_section.target_features`, `wasm:GLOBAL`, `wasm:I32`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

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
- `wasm-ld -no-gc-sections --shared-memory --max-memory=131072 --no-entry -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
