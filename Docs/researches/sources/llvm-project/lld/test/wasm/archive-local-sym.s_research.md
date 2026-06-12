# Research: sources/llvm-project/lld/test/wasm/archive-local-sym.s

## Purpose
This WebAssembly lit test covers WebAssembly archive/member extraction. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, llvm-ar, FileCheck, not, split-file, rm.
- Symbols/directives/data keys: .functype foo () -> (), .globl _start, _start, .functype _start () -> (), foo.
- FileCheck/check prefixes: CHECK.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: split-file %s %t; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/foo.o %t/foo.s; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/main.o %t/main.s; rm -f %t/libfoo.a; ... (6 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, llvm-ar, FileCheck, not, split-file, rm.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 6 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 25 lines.
- Split-file markers: #--- main.s, #--- foo.s.
- Command summary: split-file %s %t; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/foo.o %t/foo.s; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown -o %t/main.o %t/main.s; rm -f %t/libfoo.a; ... (6 RUN directives total)
- Representative symbols/data:
  - `.functype foo () -> ()`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
  - `foo`
- Representative checks:
  - `CHECK: main.o: undefined symbol: foo`
