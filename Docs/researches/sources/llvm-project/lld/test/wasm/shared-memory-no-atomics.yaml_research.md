# Research: sources/llvm-project/lld/test/wasm/shared-memory-no-atomics.yaml

## Purpose
This YAML fixture covers feature validation for shared memory inputs that lack atomics support. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 3 command(s); primary tools: wasm-ld, obj2yaml, yaml2obj, FileCheck, not.
- Linker/test options exercised include `-o`, `--no-entry`, `--check-prefix`, `--shared-memory`, `--max-memory=131072`.
- Named symbols/functions/data include `linking`, `hello_str`, `.rodata.hello_str`, `target_features`, `__linear_memory`, `__indirect_function_table`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:IMPORT`, `wasm:FUNCREF`, `wasm:DATA`, `wasm:CUSTOM`, `wasm:MEMORY`.
- FileCheck prefixes used: `NO-SHARED`, `NO-SHARED-NEXT`, `NO-SHARED-NOT`, `SHARED`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.
- `not wasm-ld` commands verify failure paths without allowing successful links to satisfy the test.

## Dependencies
- LLVM test tools: `wasm-ld`, `obj2yaml`, `yaml2obj`, `FileCheck`, `not`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.
- Touches dynamic-linking paths such as `dylink.0`, imported memory/table/global entries, GOT imports, Needed entries, or rpath metadata when checked.
- Touches shared-memory/TLS feature gating, synthesized TLS symbols, memory initialization, or atomics/bulk-memory feature propagation.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.
- Negative checks are sensitive to which diagnostic is emitted first.

## Test/Build Signals
- `yaml2obj %s -o %t1.o`
- `wasm-ld --no-entry %t1.o -o - | obj2yaml | FileCheck %s --check-prefix NO-SHARED`
- `not wasm-ld --no-entry --shared-memory --max-memory=131072 %t1.o -o - 2>&1 | FileCheck %s --check-prefix SHARED`
- Assertion prefixes present: `NO-SHARED`, `NO-SHARED-NEXT`, `NO-SHARED-NOT`, `SHARED`.
