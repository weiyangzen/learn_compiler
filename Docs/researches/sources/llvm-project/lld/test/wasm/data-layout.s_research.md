# Research: sources/llvm-project/lld/test/wasm/data-layout.s

## Purpose
This WebAssembly lit test covers WebAssembly segment layout and exported boundary symbols. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck, not, cat.
- Symbols/directives/data keys: .section .data.foo,"",@, .globl foo, .hidden foo, .p2align 2, foo, .int32 1, .size foo, 4, .section .data.aligned_bar,"",@, .globl aligned_bar, .hidden aligned_bar, .p2align 4, aligned_bar, .int32 3, .size aligned_bar, 4, ... .
- FileCheck/check prefixes: CHECK, CHECK-MAX, CHECK-MAX-NEXT, CHECK-NEXT, CHECK-NO-GROWTH, CHECK-NO-GROWTH-COMPAT-ERROR, CHECK-NO-GROWTH-NEXT, CHECK-SHARED, CHECK-SHARED-NEXT, CHK64-NEXT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hello.s -o %t.hello32.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t32.o; wasm-ld -m wasm32 -no-gc-sections --export=__rodata_start --export=__rodata_end --export=__data_end --export=__heap_base --allow-undefined --no-entry -o %t32.wasm %t32.o %t.hello32.o; obj2yaml %t32.wasm | FileCheck -DPTR=I32 %s; ... (15 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, obj2yaml, FileCheck, not, cat.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 15 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-MAX, CHECK-MAX-NEXT, CHECK-NEXT, CHECK-NO-GROWTH, CHECK-NO-GROWTH-COMPAT-ERROR.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 227 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hello.s -o %t.hello32.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t32.o; wasm-ld -m wasm32 -no-gc-sections --export=__rodata_start --export=__rodata_end --export=__data_end --export=__heap_base --allow-undefined --no-entry -o %t32.wasm %t32.o %t.hello32.o; obj2yaml %t32.wasm | FileCheck -DPTR=I32 %s; ... (15 RUN directives total)
- Representative symbols/data:
  - `.section .data.foo,"",@`
  - `.globl foo`
  - `.hidden foo`
  - `.p2align 2`
  - `foo`
  - `.int32 1`
  - `.size foo, 4`
  - `.section .data.aligned_bar,"",@`
  - `.globl aligned_bar`
  - `.hidden aligned_bar`
- Representative checks:
  - `CHECK: - Type: MEMORY`
  - `CHECK-NEXT: Memories:`
  - `CHK64-NEXT: - Flags: [ IS_64 ]`
  - `CHECK-NEXT: Minimum: 0x2`
  - `CHECK-NEXT: - Type: GLOBAL`
  - `CHECK-NEXT: Globals:`
