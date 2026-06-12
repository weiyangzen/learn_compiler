# Research: sources/llvm-project/lld/test/wasm/tls-init-symbols.s

## Purpose
This assembly LIT test covers synthesized TLS initialization symbols and their visibility. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-no-gc-sections`, `--shared-memory`, `-d`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefixes`.
- Named symbols/functions/data include `_start`, `tls_sym`, `name`, `__wasm_call_ctors`, `__wasm_init_tls`, `__wasm_init_memory`, `__wasm_apply_global_tls_relocs`.
- Relevant source or checked wasm sections include `.tdata.tls_sym`, `.custom_section.target_features`, `wasm:CUSTOM`.
- Relocation/addressing modifiers visible include `@GOT@TLS`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-NEXT`.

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
- `wasm-ld -no-gc-sections --shared-memory -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump -d --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck %s --check-prefixes DIS`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`, `DIS`, `DIS-NEXT`.
