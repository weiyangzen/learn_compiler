# Research: sources/llvm-project/lld/test/wasm/comdats.ll

## Purpose
This WebAssembly lit test covers WebAssembly COMDAT selection and duplicate elimination. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, obj2yaml, FileCheck.
- Symbols/directives/data keys: entry, @__wasm_call_ctors, @comdatFn, @_start, target triple.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llc -filetype=obj -mtriple=wasm32-unknown-uknown-wasm %p/Inputs/comdat1.ll -o %t1.o; llc -filetype=obj -mtriple=wasm32-unknown-uknown-wasm %p/Inputs/comdat2.ll -o %t2.o; llc -filetype=obj -mtriple=wasm32-unknown-uknown-wasm %s -o %t.o; wasm-ld --export-dynamic -o %t.wasm %t.o %t1.o %t2.o; ... (5 RUN directives total)

## Dependencies
- Tooling: wasm-ld, obj2yaml, FileCheck.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 5 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 90 lines.
- Command summary: llc -filetype=obj -mtriple=wasm32-unknown-uknown-wasm %p/Inputs/comdat1.ll -o %t1.o; llc -filetype=obj -mtriple=wasm32-unknown-uknown-wasm %p/Inputs/comdat2.ll -o %t2.o; llc -filetype=obj -mtriple=wasm32-unknown-uknown-wasm %s -o %t.o; wasm-ld --export-dynamic -o %t.wasm %t.o %t1.o %t2.o; ... (5 RUN directives total)
- Representative symbols/data:
  - `entry`
  - `@__wasm_call_ctors`
  - `@comdatFn`
  - `@_start`
  - `target triple`
- Representative checks:
  - `CHECK: - Type: GLOBAL`
  - `CHECK-NEXT: Globals:`
  - `CHECK-NEXT: - Index: 0`
  - `CHECK-NEXT: Type: I32`
  - `CHECK-NEXT: Mutable: true`
  - `CHECK-NEXT: InitExpr:`
