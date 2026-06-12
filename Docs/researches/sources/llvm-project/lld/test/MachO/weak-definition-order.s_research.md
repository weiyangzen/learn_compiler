# Research: sources/llvm-project/lld/test/MachO/weak-definition-order.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, split-file, rm, cat.
- Symbols/directives/data keys: .globl _foo, .weak_definition _foo, .section __TEXT,weak1;, _foo, .section __TEXT,weak2, .globl _main, _main.
- FileCheck/check prefixes: DYLIB1, DYLIB2, WEAK1, WEAK2.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak1.s -o %t/weak1.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak2.s -o %t/weak2.o; ... (14 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, split-file, rm, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 14 RUN directive(s).
- FileCheck evidence: 4 representative local check line(s), prefixes DYLIB1, DYLIB2, WEAK1, WEAK2.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 49 lines.
- Split-file markers: #--- weak1.s, #--- weak2.s, #--- test.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak1.s -o %t/weak1.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak2.s -o %t/weak2.o; ... (14 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `.weak_definition _foo`
  - `.section __TEXT,weak1;`
  - `_foo`
  - `.section __TEXT,weak2`
  - `.globl _main`
  - `_main`
- Representative checks:
  - `WEAK1: O __TEXT,weak1 _foo`
  - `WEAK2: O __TEXT,weak2 _foo`
  - `DYLIB1: __DATA __la_symbol_ptr 0x{{[0-9a-f]*}} pointer 0 libweak1 _foo`
  - `DYLIB2: __DATA __la_symbol_ptr 0x{{[0-9a-f]*}} pointer 0 libweak2 _foo`
