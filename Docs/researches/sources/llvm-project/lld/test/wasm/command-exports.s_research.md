# Research: sources/llvm-project/lld/test/wasm/command-exports.s

## Purpose
This WebAssembly lit test covers WebAssembly command-line export behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- Symbols/directives/data keys: .globl foo_i32, foo_i32, .functype foo_i32 (i32, i32) -> (i32), .globl foo_f64, foo_f64, .functype foo_f64 (f64, f64) -> (f64), .globl some_ctor, some_ctor, .functype some_ctor () -> (), .globl some_dtor, some_dtor, .functype some_dtor () -> (), .hidden __cxa_atexit, .globl __cxa_atexit, ... .
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld --no-entry %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s

## Dependencies
- Tooling: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 3 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 114 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld --no-entry %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s
- Representative symbols/data:
  - `.globl foo_i32`
  - `foo_i32`
  - `.functype foo_i32 (i32, i32) -> (i32)`
  - `.globl foo_f64`
  - `foo_f64`
  - `.functype foo_f64 (f64, f64) -> (f64)`
  - `.globl some_ctor`
  - `some_ctor`
  - `.functype some_ctor () -> ()`
  - `.globl some_dtor`
- Representative checks:
  - `CHECK: - Type: EXPORT`
  - `CHECK-NEXT: Exports:`
  - `CHECK-NEXT: - Name: memory`
  - `CHECK-NEXT: Kind: MEMORY`
  - `CHECK-NEXT: Index: 0`
  - `CHECK-NEXT: - Name: foo_i32`
