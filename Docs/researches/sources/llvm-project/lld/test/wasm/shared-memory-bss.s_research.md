# Research: sources/llvm-project/lld/test/wasm/shared-memory-bss.s

## Purpose
This assembly LIT test covers shared-memory handling for BSS segments and passive/active data layout. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`, `--shared-memory`, `-d`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefix=YAML`.
- Named symbols/functions/data include `foo`, `bar`.
- Relevant source or checked wasm sections include `.bss.foo`, `.data.bar`, `.custom_section.target_features`, `wasm:DATA`, `wasm:CUSTOM`.
- FileCheck prefixes used: `1`, `2`, `CHECK`, `CHECK-NEXT`, `YAML`, `YAML-NEXT`.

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

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -shared --shared-memory -o %t.so %t.o`
- `llvm-objdump -d --no-show-raw-insn --no-leading-addr %t.so | FileCheck %s`
- `obj2yaml %t.so | FileCheck %s --check-prefix=YAML`
- Assertion prefixes present: `1`, `2`, `CHECK`, `CHECK-NEXT`, `YAML`, `YAML-NEXT`.
