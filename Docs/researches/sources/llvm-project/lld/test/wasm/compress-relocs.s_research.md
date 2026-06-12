# Research: sources/llvm-project/lld/test/wasm/compress-relocs.s

## Purpose
This WebAssembly lit test covers WebAssembly relocation compression. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, opt, llvm-objdump, FileCheck, not, rm, cat, sed.
- Symbols/directives/data keys: .globl _start, _start, .functype _start () -> (), .globl func_ret_i64, func_ret_i64, .functype func_ret_i64 () -> (i64), .globl func_ret_i32, func_ret_i32, .functype func_ret_i32 () -> (i32), i32_global, .globaltype i32_global, i32, i32_tag, .tagtype i32_tag i32, .globl test_memory_and_indirect_call_relocs, ... .
- FileCheck/check prefixes: CHECK.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -mattr=+reference-types,+exception-handling -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o; wasm-ld --export-dynamic -o %t.wasm %t.o; llvm-objdump -d %t.wasm | FileCheck %s; wasm-ld --export-dynamic -O2 -o %t-opt.wasm %t.o; ... (8 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, opt, llvm-objdump, FileCheck, not, rm, cat, sed.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 8 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 130 lines.
- Command summary: llvm-mc -mattr=+reference-types,+exception-handling -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o; wasm-ld --export-dynamic -o %t.wasm %t.o; llvm-objdump -d %t.wasm | FileCheck %s; wasm-ld --export-dynamic -O2 -o %t-opt.wasm %t.o; ... (8 RUN directives total)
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
  - `i32_global`
- Representative checks:
  - `CHECK: test_memory_and_indirect_call_relocs`
  - `CHECK: 41 90 80 84 80 00 i32.const 65552`
  - `CHECK: 11 80 80 80 80 00 80 80 80 80 00 call_indirect 0`
  - `CHECK: 28 02 94 80 84 80 00 i32.load 65556`
  - `CHECK: 11 81 80 80 80 00 80 80 80 80 00 call_indirect 1`
  - `CHECK: 41 81 80 80 80 00 i32.const 1`
