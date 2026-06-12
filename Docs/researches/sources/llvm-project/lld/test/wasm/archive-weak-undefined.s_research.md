# Research: sources/llvm-project/lld/test/wasm/archive-weak-undefined.s

## Purpose
This WebAssembly lit test covers undefined-symbol diagnostics, spelling corrections, and C++/C hints. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, llvm-ar, obj2yaml, FileCheck, not, rm.
- Symbols/directives/data keys: .functype ret32 () -> (i32), .globl _start, _start, .functype _start () -> ().
- FileCheck/check prefixes: CHECK, CHECK-DATA, CHECK-NOT.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hello.s -o %t.hello.o; rm -f %t.a; ... (11 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, llvm-ar, obj2yaml, FileCheck, not, rm.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.
- Undefined-symbol tests depend on both linker policy and diagnostic wording/hints.

## Test/Build Signals
- Run with lit; this file has 11 RUN directive(s).
- FileCheck evidence: 4 representative local check line(s), prefixes CHECK, CHECK-DATA, CHECK-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 44 lines.
- Command summary: llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %s -o %t.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/ret32.s -o %t.ret32.o; llvm-mc -filetype=obj -triple=wasm32-unknown-unknown %p/Inputs/hello.s -o %t.hello.o; rm -f %t.a; ... (11 RUN directives total)
- Representative symbols/data:
  - `.functype ret32 () -> (i32)`
  - `.globl _start`
  - `_start`
  - `.functype _start () -> ()`
- Representative checks:
  - `CHECK-NOT: Type: DATA`
  - `CHECK-DATA: Type: DATA`
  - `CHECK: Name: 'undefined_weak:ret32'`
  - `CHECK-NOT: Name: ret32`
