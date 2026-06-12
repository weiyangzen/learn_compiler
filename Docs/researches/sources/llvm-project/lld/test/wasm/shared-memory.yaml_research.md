# Research: sources/llvm-project/lld/test/wasm/shared-memory.yaml

## Purpose
This YAML fixture covers shared-memory linking, imported memory constraints, and atomics/bulk-memory feature requirements. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case. It also documents an expected failure or diagnostic path.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 6 command(s); primary tools: wasm-ld, obj2yaml, yaml2obj, FileCheck, not.
- Linker/test options exercised include `-o`, `--no-entry`, `--no-gc-sections`, `--shared-memory`, `--features=atomics`, `--check-prefix`, `--max-memory=100000`, `--max-memory=131072`, `--features=bulk-memory`, `--relocatable`.
- Named symbols/functions/data include `linking`, `hello_str`, `.rodata.hello_str`, `__linear_memory`, `__indirect_function_table`, `FileHeader`, `Sections`.
- Relevant source or checked wasm sections include `wasm:IMPORT`, `wasm:FUNCREF`, `wasm:DATA`, `wasm:CUSTOM`, `wasm:MEMORY`.
- FileCheck prefixes used: `ATOMICS-RELOCATABLE`, `ATOMICS-RELOCATABLE-NEXT`, `SHARED`, `SHARED-NEXT`, `SHARED-NO-ATOMICS`, `SHARED-NO-BULK-MEM`, `SHARED-UNALIGNED`, `XUN`.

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
- `wasm-ld --no-entry --no-gc-sections --shared-memory --features=atomics,bulk-memory %t1.o -o - | obj2yaml | FileCheck %s --check-prefix SHARED`
- `not wasm-ld --no-entry --no-gc-sections --shared-memory --max-memory=100000 %t1.o -o - 2>&1 | FileCheck %s --check-prefix SHARED-UNALIGNED`
- `not wasm-ld --no-entry --no-gc-sections --shared-memory --max-memory=131072 --features=bulk-memory %t1.o -o - 2>&1 | FileCheck %s --check-prefix SHARED-NO-ATOMICS`
- `not wasm-ld --no-entry --no-gc-sections --shared-memory --max-memory=131072 --features=atomics %t1.o -o - 2>&1 | FileCheck %s --check-prefix SHARED-NO-BULK-MEM`
- `wasm-ld --relocatable --features=atomics %t1.o -o - | obj2yaml | FileCheck %s --check-prefix ATOMICS-RELOCATABLE`
- Assertion prefixes present: `ATOMICS-RELOCATABLE`, `ATOMICS-RELOCATABLE-NEXT`, `SHARED`, `SHARED-NEXT`, `SHARED-NO-ATOMICS`, `SHARED-NO-BULK-MEM`, `SHARED-UNALIGNED`, `XUN`.
