# Research: sources/llvm-project/lld/test/wasm/tls-relocations.s

## Purpose
This assembly LIT test covers TLS relocation encodings and linker rewriting. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 4 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck, llvm-objdump.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `-pie`, `-no-gc-sections`, `--shared-memory`, `--no-entry`, `-d`, `--no-show-raw-insn`, `--no-leading-addr`, `--check-prefix=ASM`.
- Named symbols/functions/data include `tls_sym`, `data_sym`.
- Relevant source or checked wasm sections include `data`, `tls_sec`, `.custom_section.target_features`, `wasm:GLOBAL`, `wasm:I32`.
- FileCheck prefixes used: `ASM`, `ASM-EMPTY`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.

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
- Touches symbol resolution and relocation handling, including diagnostic and stable symbol table edge cases.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s`
- `wasm-ld -pie -no-gc-sections --shared-memory --no-entry -o %t.wasm %t.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `llvm-objdump -d --no-show-raw-insn --no-leading-addr %t.wasm | FileCheck --check-prefix=ASM %s --`
- Assertion prefixes present: `ASM`, `ASM-EMPTY`, `ASM-NEXT`, `CHECK`, `CHECK-NEXT`.
