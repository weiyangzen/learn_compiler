# Research: sources/llvm-project/lld/test/wasm/compress-relocs64.s

## Purpose
This WebAssembly lit test covers WebAssembly relocation compression. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, opt, llvm-objdump, FileCheck, cat, sed.
- Symbols/directives/data keys: .globl _start, _start, .functype _start () -> (), .globl func_ret_i64, func_ret_i64, .functype func_ret_i64 () -> (i64), .globl func_ret_i32, func_ret_i32, .functype func_ret_i32 () -> (i32), .globl test_memory_and_indirect_call_relocs, test_memory_and_indirect_call_relocs, .functype test_memory_and_indirect_call_relocs () -> (), .globl test_relative_relocs, test_relative_relocs, ... .
- FileCheck/check prefixes: CHECK.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm64-unknown-unknown %s -o %t.o; wasm-ld -mwasm64 --export-dynamic -o %t.wasm %t.o; llvm-objdump -d %t.wasm | FileCheck %s; wasm-ld -mwasm64 --export-dynamic -O2 -o %t-opt.wasm %t.o; ... (7 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, opt, llvm-objdump, FileCheck, cat, sed.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 7 RUN directive(s).
- FileCheck evidence: 6 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 93 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm64-unknown-unknown %s -o %t.o; wasm-ld -mwasm64 --export-dynamic -o %t.wasm %t.o; llvm-objdump -d %t.wasm | FileCheck %s; wasm-ld -mwasm64 --export-dynamic -O2 -o %t-opt.wasm %t.o; ... (7 RUN directives total)
- Representative symbols/data:
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
  - `.globl func_ret_i64`
  - `func_ret_i64`
  - `.functype func_ret_i64 () -> (i64)`
  - `.globl func_ret_i32`
  - `func_ret_i32`
  - `.functype func_ret_i32 () -> (i32)`
  - `.globl test_memory_and_indirect_call_relocs`
- Representative checks:
  - `CHECK: test_memory_and_indirect_call_relocs`
  - `CHECK: 42 90 80 84 80 80 80 80 80 80 00 i64.const 65552`
  - `CHECK: 29 03 98 80 84 80 80 80 80 80 80 00 i64.load 65560`
  - `CHECK: 42 81 80 80 80 80 80 80 80 80 00 i64.const 1`
  - `CHECK: test_relative_relocs`
  - `CHECK: 42 83 80 80 80 80 80 80 80 80 00 i64.const 3`
