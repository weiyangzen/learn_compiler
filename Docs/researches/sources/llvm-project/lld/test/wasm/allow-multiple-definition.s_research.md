# Research: sources/llvm-project/lld/test/wasm/allow-multiple-definition.s

## Purpose
This WebAssembly lit test covers WebAssembly duplicate definition handling. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, llvm-objdump, FileCheck, not, diff, cat, sed.
- Symbols/directives/data keys: .hidden foo, .globl foo, foo, .functype foo () -> (i32), .globl _start, _start, .functype _start () -> (i32).
- FileCheck/check prefixes: CHECK, REVERT, WARN.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t1; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/allow-multiple-definition.s -o %t2; not wasm-ld %t1 %t2 -o /dev/null; not wasm-ld --allow-multiple-definition --no-allow-multiple-definition %t1 %t2 -o /dev/null; ... (13 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, llvm-objdump, FileCheck, not, diff, cat, sed.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 13 RUN directive(s).
- FileCheck evidence: 3 representative local check line(s), prefixes CHECK, REVERT, WARN.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 39 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t1; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/allow-multiple-definition.s -o %t2; not wasm-ld %t1 %t2 -o /dev/null; not wasm-ld --allow-multiple-definition --no-allow-multiple-definition %t1 %t2 -o /dev/null; ... (13 RUN directives total)
- Representative symbols/data:
  - `.hidden foo`
  - `.globl foo`
  - `foo`
  - `.functype foo () -> (i32)`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> (i32)`
- Representative checks:
  - `WARN: warning: duplicate symbol: foo`
  - `CHECK: i32.const 0`
  - `REVERT: i32.const 1`
