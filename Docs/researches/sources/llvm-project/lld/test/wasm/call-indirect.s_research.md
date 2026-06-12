# Research: sources/llvm-project/lld/test/wasm/call-indirect.s

## Purpose
This WebAssembly lit test covers WebAssembly indirect-call/type relocation behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- Symbols/directives/data keys: .globl foo, foo, .functype foo () -> (i32), .globl _start, _start, .functype _start () -> (), .section .text,"",@, .globl call_ptr, call_ptr, .functype call_ptr (i32) -> (), .globl indirect_func, .section .data.indirect_func,"",@, indirect_func, .int32 foo, ... .
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -mcpu=mvp -o %t.o %s; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -mcpu=mvp %p/Inputs/call-indirect.s -o %t2.o; wasm-ld --export-dynamic -o %t.wasm %t2.o %t.o; obj2yaml %t.wasm | FileCheck %s

## Dependencies
- Tooling: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 4 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 166 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -mcpu=mvp -o %t.o %s; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -mcpu=mvp %p/Inputs/call-indirect.s -o %t2.o; wasm-ld --export-dynamic -o %t.wasm %t2.o %t.o; obj2yaml %t.wasm | FileCheck %s
- Representative symbols/data:
  - `.globl foo`
  - `foo`
  - `.functype foo () -> (i32)`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
  - `.section .text,"",@`
  - `.globl call_ptr`
  - `call_ptr`
  - `.functype call_ptr (i32) -> ()`
- Representative checks:
  - `CHECK: !WASM`
  - `CHECK-NEXT: FileHeader:`
  - `CHECK-NEXT: Version: 0x1`
  - `CHECK-NEXT: Sections:`
  - `CHECK-NEXT: - Type: TYPE`
  - `CHECK-NEXT: Signatures:`
