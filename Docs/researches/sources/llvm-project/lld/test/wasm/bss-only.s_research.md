# Research: sources/llvm-project/lld/test/wasm/bss-only.s

## Purpose
This WebAssembly lit test covers WebAssembly BSS/zero data layout. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- Symbols/directives/data keys: .section .bss.a,"",@, .globl a, a, .size a, 1000, .section .bss.b,"",@, .globl b, b, .int32 0, .size b, 4.
- FileCheck/check prefixes: CHECK, CHECK-NEXT, CHECK-NOT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld -no-gc-sections --no-entry --export=__data_end %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s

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
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-NEXT, CHECK-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 46 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld -no-gc-sections --no-entry --export=__data_end %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s
- Representative symbols/data:
  - `.section .bss.a,"",@`
  - `.globl a`
  - `a`
  - `.size a, 1000`
  - `.section .bss.b,"",@`
  - `.globl b`
  - `b`
  - `.int32 0`
  - `.size b, 4`
- Representative checks:
  - `CHECK-NOT: - Type: DATA`
  - `CHECK: - Type: GLOBAL`
  - `CHECK-NEXT: Globals:`
  - `CHECK-NEXT: - Index: 0`
  - `CHECK-NEXT: Type: I32`
  - `CHECK-NEXT: Mutable: true`
