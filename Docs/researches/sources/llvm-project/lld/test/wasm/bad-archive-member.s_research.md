# Research: sources/llvm-project/lld/test/wasm/bad-archive-member.s

## Purpose
This WebAssembly lit test covers WebAssembly archive/member extraction. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, llvm-ar, FileCheck, not, rm, mkdir.
- Symbols/directives/data keys: .globl _start, _start.
- FileCheck/check prefixes: CHECK.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t.dir; mkdir -p %t.dir; llvm-mc -filetype=obj -triple=x86_64-pc-linux -o %t.dir/elf.o %s; llvm-ar rcs %t.dir/libfoo.a %t.dir/elf.o; ... (5 RUN directives total)

## Dependencies
- Tooling: wasm-ld, llvm-mc, llvm-ar, FileCheck, not, rm, mkdir.
- Lit constraints: REQUIRES: x86.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 5 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 12 lines.
- Command summary: rm -rf %t.dir; mkdir -p %t.dir; llvm-mc -filetype=obj -triple=x86_64-pc-linux -o %t.dir/elf.o %s; llvm-ar rcs %t.dir/libfoo.a %t.dir/elf.o; ... (5 RUN directives total)
- Representative symbols/data:
  - `.globl _start`
  - `_start`
- Representative checks:
  - `CHECK: warning: {{.*}}libfoo.a: archive member 'elf.o' is neither Wasm object file nor LLVM bitcode`
