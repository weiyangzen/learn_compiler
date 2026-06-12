# Research: sources/llvm-project/lld/test/wasm/compact-imports.s

## Purpose
This WebAssembly lit test covers WebAssembly compact import layout. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, llvm-readobj, obj2yaml, FileCheck, diff.
- Symbols/directives/data keys: .functype foo () -> (), .functype bar () -> (), .globl _start, _start, .functype _start () -> (), .section .custom_section.target_features,"",@.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld --unresolved-symbols=import-dynamic %t.o -o %t.wasm; llvm-readobj --sections %t.wasm | FileCheck %s

## Dependencies
- Tooling: wasm-ld, llvm-mc, llvm-readobj, obj2yaml, FileCheck, diff.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 3 RUN directive(s).
- FileCheck evidence: 2 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 28 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld --unresolved-symbols=import-dynamic %t.o -o %t.wasm; llvm-readobj --sections %t.wasm | FileCheck %s
- Representative symbols/data:
  - `.functype foo () -> ()`
  - `.functype bar () -> ()`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
  - `.section .custom_section.target_features,"",@`
- Representative checks:
  - `CHECK: Type: IMPORT (0x2)`
  - `CHECK-NEXT: Size: 20`
