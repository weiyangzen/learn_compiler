# Research: sources/llvm-project/lld/test/wasm/tls.s

## Purpose
This assembly LIT test covers shared-memory TLS layout, __wasm_init_tls, and GOT@TLS globals. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 8 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-no-gc-sections`, `--shared-memory`, `--max-memory=131072`, `--no-entry`, `-d`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefix=ASM`, `--no-merge-data-segments` and additional flags.
- Named symbols/functions/data include `tls1_addr`, `tls2_addr`, `tls3_addr`, `tls_align`, `tls1_got_addr`, `no_tls`, `tls1`, `tls2`, `tls3`, `__tls_base`, `__tls_align`, `GOT.data.internal.tls1` and more.
- Relevant source or checked wasm sections include `.bss.no_tls`, `.tdata.tls1`, `sec_tls2`, `sec_tls3`, `.custom_section.target_features`, `wasm:GLOBAL`, `wasm:I32`, `wasm:IMPORT`.
- Relocation/addressing modifiers visible include `@TLSREL`, `@GOT@TLS`.
- FileCheck prefixes used: `ASM`, `ASM-EMPTY`, `ASM-LABEL`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`, `RELOC`, `RELOC-NEXT`.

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
- `wasm-ld -no-gc-sections --shared-memory --max-memory=131072 --no-entry -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump -d --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck --check-prefix=ASM %s --`
- `wasm-ld -no-gc-sections --shared-memory --max-memory=131072 --no-merge-data-segments --no-entry -o %t2.wasm %t.o`
- `obj2yaml %t2.wasm | FileCheck %s`
- `wasm-ld --relocatable -o %t3.wasm %t.o`
- `obj2yaml %t3.wasm | FileCheck %s --check-prefix=RELOC`
- Assertion prefixes present: `ASM`, `ASM-EMPTY`, `ASM-LABEL`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`, `RELOC`, `RELOC-NEXT`.
