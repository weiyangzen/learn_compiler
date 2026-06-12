# Research: sources/llvm-project/lld/test/wasm/custom-section-name.ll

## Purpose
This WebAssembly lit test covers WebAssembly custom section naming/alignment. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, obj2yaml, FileCheck, not, cat.
- Symbols/directives/data keys: @bss, @foo, @bar, @baz, target triple.
- FileCheck/check prefixes: BSS-NEXT, CHECK-LABEL, CHECK-NEXT, NO-BSS-NOT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llc -filetype=obj -mattr=-bulk-memory %s -o %t.o; wasm-ld -no-gc-sections --no-entry -o %t.wasm %t.o; obj2yaml %t.wasm | FileCheck %s --check-prefixes=CHECK,NO-BSS; wasm-ld -no-gc-sections --no-entry --import-memory -o %t.bss.wasm %t.o; ... (7 RUN directives total)

## Dependencies
- Tooling: wasm-ld, obj2yaml, FileCheck, not, cat.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 7 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes BSS-NEXT, CHECK-LABEL, CHECK-NEXT, NO-BSS-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 62 lines.
- Command summary: llc -filetype=obj -mattr=-bulk-memory %s -o %t.o; wasm-ld -no-gc-sections --no-entry -o %t.wasm %t.o; obj2yaml %t.wasm | FileCheck %s --check-prefixes=CHECK,NO-BSS; wasm-ld -no-gc-sections --no-entry --import-memory -o %t.bss.wasm %t.o; ... (7 RUN directives total)
- Representative symbols/data:
  - `@bss`
  - `@foo`
  - `@bar`
  - `@baz`
  - `target triple`
- Representative checks:
  - `CHECK-LABEL: - Type: DATA`
  - `CHECK-NEXT: Segments:`
  - `CHECK-NEXT: - SectionOffset: 8`
  - `CHECK-NEXT: InitFlags: 0`
  - `CHECK-NEXT: Offset:`
  - `CHECK-NEXT: Opcode: I32_CONST`
