# Research: sources/llvm-project/lld/test/wasm/tls-implicit.yaml

## Purpose
This YAML fixture covers implicit TLS detection from YAML-defined sections or symbols. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 2 command(s); primary tools: wasm-ld, yaml2obj.
- Linker/test options exercised include `-o`, `--shared-memory`.
- Named symbols/functions/data include `linking`, `_start`, `bar`, `.mydata`, `target_features`, `__linear_memory`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:TYPE`, `wasm:IMPORT`, `wasm:FUNCTION`, `wasm:DATACOUNT`, `wasm:CODE`, `wasm:R_WASM_MEMORY_ADDR_TLS_SLEB`, `wasm:DATA`, `wasm:CUSTOM`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `wasm-ld`, `yaml2obj`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches shared-memory/TLS feature gating, synthesized TLS symbols, memory initialization, or atomics/bulk-memory feature propagation.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `yaml2obj %s -o %t.o`
- `wasm-ld --shared-memory -o %t.wasm %t.o`
