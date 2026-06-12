# Research: sources/llvm-project/lld/test/wasm/archive.s

## Purpose
This WebAssembly lit test covers WebAssembly archive/member extraction. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, opt, llvm-nm, llvm-ar, FileCheck, not, rm, cat, sed.
- Symbols/directives/data keys: .functype foo () -> (i32), .functype missing_func () -> (), .globl _start, _start, .functype _start () -> ().
- FileCheck/check prefixes: CHECK, CHECK-DUP, CHECK-NEXT, CHECK-NOT, CHECK-UNDEFINED.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %s -o %t.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %S/Inputs/archive1.s -o %t.a1.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %S/Inputs/archive2.s -o %t.a2.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %S/Inputs/archive3.s -o %t.a3.o; ... (15 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, opt, llvm-nm, llvm-ar, FileCheck, not, rm, cat, sed.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 15 RUN directive(s).
- FileCheck evidence: 10 representative local check line(s), prefixes CHECK, CHECK-DUP, CHECK-NEXT, CHECK-NOT, CHECK-UNDEFINED.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 54 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %s -o %t.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %S/Inputs/archive1.s -o %t.a1.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %S/Inputs/archive2.s -o %t.a2.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -filetype=obj %S/Inputs/archive3.s -o %t.a3.o; ... (15 RUN directives total)
- Representative symbols/data:
  - `.functype foo () -> (i32)`
  - `.functype missing_func () -> ()`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
- Representative checks:
  - `CHECK-UNDEFINED: undefined symbol: missing_func`
  - `CHECK: 00000016 T _start`
  - `CHECK-NEXT: 0000000a T archive2_symbol`
  - `CHECK-NEXT: 00000001 T bar`
  - `CHECK-NEXT: 0000000d T foo`
  - `CHECK-NEXT: U missing_func`
