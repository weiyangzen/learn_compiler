# Research: sources/llvm-project/lld/test/wasm/comdat-sections.s

## Purpose
This WebAssembly lit test covers WebAssembly COMDAT selection and duplicate elimination. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- Symbols/directives/data keys: .functype foo () -> (), .globl _start, .type _start,@function, _start, .functype _start () -> ().
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -triple=wasm32 -filetype=obj %p/Inputs/comdat1.s -o %t1.o; llvm-mc -triple=wasm32 -filetype=obj %p/Inputs/comdat2.s -o %t2.o; llvm-mc -triple=wasm32 -filetype=obj %s -o %t.o; wasm-ld  -o %t.wasm %t.o %t1.o %t2.o; ... (5 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, obj2yaml, FileCheck.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 5 RUN directive(s).
- FileCheck evidence: 3 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 22 lines.
- Command summary: llvm-mc -triple=wasm32 -filetype=obj %p/Inputs/comdat1.s -o %t1.o; llvm-mc -triple=wasm32 -filetype=obj %p/Inputs/comdat2.s -o %t2.o; llvm-mc -triple=wasm32 -filetype=obj %s -o %t.o; wasm-ld  -o %t.wasm %t.o %t1.o %t2.o; ... (5 RUN directives total)
- Representative symbols/data:
  - `.functype foo () -> ()`
  - `.globl _start`
  - `.type _start,@function`
  - `_start`
  - `.functype _start () -> ()`
- Representative checks:
  - `CHECK: - Type: CUSTOM`
  - `CHECK-NEXT: Name: .debug_foo`
  - `CHECK-NEXT: Payload: 010000007B00000000000000`
