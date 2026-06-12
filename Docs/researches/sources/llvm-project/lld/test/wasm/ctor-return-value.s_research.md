# Research: sources/llvm-project/lld/test/wasm/ctor-return-value.s

## Purpose
This WebAssembly lit test covers WebAssembly constructor setup/ordering. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- Symbols/directives/data keys: .functype __wasm_call_ctors () -> (), .globl myctor, myctor, .functype myctor () -> (i32), .globl _start, _start, .functype _start () -> (), .section .init_array.100,"",@, .p2align 2, .int32 myctor, .type __wasm_call_ctors,@function.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s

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
- File length: 52 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s
- Representative symbols/data:
  - `.functype __wasm_call_ctors () -> ()`
  - `.globl myctor`
  - `myctor`
  - `.functype myctor () -> (i32)`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
  - `.section .init_array.100,"",@`
  - `.p2align 2`
  - `.int32 myctor`
- Representative checks:
  - `CHECK: - Type: CODE`
  - `CHECK-NEXT: Functions:`
  - `CHECK-NEXT: - Index: 0`
  - `CHECK-NEXT: Locals: []`
  - `CHECK-NEXT: Body: 10011A10011A10011A0B`
  - `CHECK-NEXT: - Index: 1`
