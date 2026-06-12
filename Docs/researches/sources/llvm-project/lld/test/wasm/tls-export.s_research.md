# Research: sources/llvm-project/lld/test/wasm/tls-export.s

## Purpose
This assembly LIT test covers exporting TLS-related symbols and functions. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 6 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, split-file.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-shared`, `--shared-memory`, `-pie`.
- Named symbols/functions/data include `tls1`, `_start`, `__wasm_call_ctors`.
- Relevant source or checked wasm sections include `.tdata.tls1`, `.custom_section.target_features`, `wasm:TYPE`, `wasm:GLOBAL`, `wasm:I32`, `wasm:EXPORT`.
- Relocation/addressing modifiers visible include `@TLSREL`.
- FileCheck prefixes used: `CHECK`, `CHECK-NEXT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`, `split-file`.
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
- `split-file %s %t`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/define-tls.o %t/define-tls.s`
- `wasm-ld -shared -o %t/define-tls.so %t/define-tls.o`
- `obj2yaml %t/define-tls.so | FileCheck %s`
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/use-tls.o %t/use-tls.s`
- `wasm-ld --shared-memory -pie -o %t/use-tls.wasm %t/define-tls.so %t/use-tls.o`
- Assertion prefixes present: `CHECK`, `CHECK-NEXT`.
