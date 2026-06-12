# Research: sources/llvm-project/lld/test/wasm/strip-all.s

## Purpose
This assembly LIT test covers --strip-all removal of names, linking metadata, and debug/custom sections. It uses the file's own RUN/CHECK lines and object declarations to pin wasm-ld behavior for this case.

## Important APIs/Data Structures
- LIT `RUN:` pipeline with 9 command(s); primary tools: llvm-mc, wasm-ld, obj2yaml, FileCheck.
- Linker/test options exercised include `-filetype=obj`, `-triple=wasm32-unknown-unknown`, `-o`, `--strip-all`, `-s`, `--keep-section=name`, `--check-prefix=CHECK-NAME`, `--keep-section=target_features`, `--check-prefix=CHECK-FEATURES`.
- Named symbols/functions/data include `_start`, `name`, `target_features`.
- Relevant source or checked wasm sections include `.custom_section.target_features`.
- FileCheck prefixes used: `CHECK-FEATURES`, `CHECK-NAME`, `CHECK-NAME-NOT`, `CHECK-NOT`.

## Control Flow
- The test materializes inputs with assembler, IR, or YAML conversion commands where needed, then invokes `wasm-ld` with the mode under test.
- The output or diagnostics are inspected with object dump/YAML/read tools and `FileCheck` prefixes.

## Dependencies
- LLVM test tools: `llvm-mc`, `wasm-ld`, `obj2yaml`, `FileCheck`.
- Uses LLVM lit substitutions such as `%s`, `%t`, `%S`, and `%p` and the wasm lld test environment.

## Integration Points
- Exercises the WebAssembly lld command-line contract and emitted wasm/object format rather than a library API.

## Risks
- Assertions often depend on stable wasm section ordering, symbol indexes, table indexes, and exact diagnostic spelling.
- Coverage is scoped to the explicit RUN flag combinations in this file.

## Test/Build Signals
- `llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.start.o`
- `wasm-ld --strip-all -o %t.wasm %t.start.o`
- `obj2yaml %t.wasm | FileCheck %s`
- `wasm-ld -s -o %t2.wasm %t.start.o`
- `obj2yaml %t2.wasm | FileCheck %s`
- `wasm-ld --strip-all --keep-section=name -o %t3.wasm %t.start.o`
- `obj2yaml %t3.wasm | FileCheck --check-prefix=CHECK-NAME %s`
- `wasm-ld --strip-all --keep-section=name --keep-section=target_features -o %t4.wasm %t.start.o`
- 1 additional RUN command(s) in the file.
- Assertion prefixes present: `CHECK-FEATURES`, `CHECK-NAME`, `CHECK-NAME-NOT`, `CHECK-NOT`.
