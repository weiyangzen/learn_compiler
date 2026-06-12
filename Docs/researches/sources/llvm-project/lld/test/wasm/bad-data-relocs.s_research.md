# Research: sources/llvm-project/lld/test/wasm/bad-data-relocs.s

## Purpose
This WebAssembly lit test covers WebAssembly data relocation diagnostics. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, FileCheck, not, cat.
- Symbols/directives/data keys: foo, .functype foo (i32) -> (), .globl _start, _start, .functype _start () -> (), .section .data,"",@, .globl bar, bar, .int32 0, .size bar, 4.
- FileCheck/check prefixes: CHECK.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; not wasm-ld -pie %t.o -o %t.wasm 2>&1 | FileCheck %s

## Dependencies
- Tooling: wasm-ld, llvm-mc, FileCheck, not, cat.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 2 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 28 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; not wasm-ld -pie %t.o -o %t.wasm 2>&1 | FileCheck %s
- Representative symbols/data:
  - `foo`
  - `.functype foo (i32) -> ()`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
  - `.section .data,"",@`
  - `.globl bar`
  - `bar`
  - `.int32 0`
  - `.size bar, 4`
- Representative checks:
  - `CHECK: wasm-ld: error: invalid runtime relocation type in data section: R_WASM_FUNCTION_INDEX_I32`
