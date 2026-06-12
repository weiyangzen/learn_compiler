# Research: sources/llvm-project/lld/test/wasm/custom-section-align.s

## Purpose
This WebAssembly lit test covers WebAssembly custom section naming/alignment. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck, not.
- Symbols/directives/data keys: .section .custom_section.__llvm_covfun,"GR",@,__covrec_A, .int32 1, .section .custom_section.__llvm_covfun,"GR",@,__covrec_B, .int32 3, .section .custom_section.foo,"GR",@,foo_A, .section .custom_section.foo,"GR",@,foo_B.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld --no-entry %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s

## Dependencies
- Tooling: wasm-ld, llvm-mc, obj2yaml, FileCheck, not.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 3 RUN directive(s).
- FileCheck evidence: 5 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 32 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t.o %s; wasm-ld --no-entry %t.o -o %t.wasm; obj2yaml %t.wasm | FileCheck %s
- Representative symbols/data:
  - `.section .custom_section.__llvm_covfun,"GR",@,__covrec_A`
  - `.int32 1`
  - `.section .custom_section.__llvm_covfun,"GR",@,__covrec_B`
  - `.int32 3`
  - `.section .custom_section.foo,"GR",@,foo_A`
  - `.section .custom_section.foo,"GR",@,foo_B`
- Representative checks:
  - `CHECK: - Type: CUSTOM`
  - `CHECK-NEXT: Name: __llvm_covfun`
  - `CHECK-NEXT: Payload: '010000000200000003000000'`
  - `CHECK-NEXT: Name: foo`
  - `CHECK-NEXT: Payload: '010000000203000000'`
