# Research: sources/llvm-project/lld/test/wasm/custom-sections.ll

## Purpose
This WebAssembly lit test covers WebAssembly custom section naming/alignment. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, obj2yaml, FileCheck, cat.
- Symbols/directives/data keys: entry, @_start, target triple.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llc -filetype=obj %s -o %t1.o; llc -filetype=obj  %S/Inputs/custom.ll -o %t2.o; wasm-ld --relocatable -o %t.wasm %t1.o %t2.o; obj2yaml %t.wasm | FileCheck %s

## Dependencies
- Tooling: wasm-ld, obj2yaml, FileCheck, cat.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 4 RUN directive(s).
- FileCheck evidence: 6 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 23 lines.
- Command summary: llc -filetype=obj %s -o %t1.o; llc -filetype=obj  %S/Inputs/custom.ll -o %t2.o; wasm-ld --relocatable -o %t.wasm %t1.o %t2.o; obj2yaml %t.wasm | FileCheck %s
- Representative symbols/data:
  - `entry`
  - `@_start`
  - `target triple`
- Representative checks:
  - `CHECK: - Type: CUSTOM`
  - `CHECK-NEXT: Name: red`
  - `CHECK-NEXT: Payload: 6578747261666F6F`
  - `CHECK-NEXT: - Type: CUSTOM`
  - `CHECK-NEXT: Name: green`
  - `CHECK-NEXT: Payload: '626172717578'`
