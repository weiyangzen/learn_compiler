# Research: sources/llvm-project/lld/test/MachO/why-load.s

## Purpose
This Mach-O lit test covers Mach-O `-why_load` archive extraction diagnostics. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-ar, FileCheck, split-file, rm, cat.
- Symbols/directives/data keys: .section __DATA,__objc_catlist, .quad 0x1234, .globl __Z3foo, __Z3foo, .globl _bar, _bar, .globl _main, _main.
- FileCheck/check prefixes: WHY-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/objc.o %t/objc.s; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/bar.o %t/bar.s; ... (14 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-ar, FileCheck, split-file, rm, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 14 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes WHY-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 83 lines.
- Split-file markers: #--- objc.s, #--- foo.s, #--- bar.s, #--- main.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/objc.o %t/objc.s; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/bar.o %t/bar.s; ... (14 RUN directives total)
- Representative symbols/data:
  - `.section __DATA,__objc_catlist`
  - `.quad 0x1234`
  - `.globl __Z3foo`
  - `__Z3foo`
  - `.globl _bar`
  - `_bar`
  - `.globl _main`
  - `_main`
- Representative checks:
  - `WHY-NOT: {{.+}} forced load of {{.+}}lib.a(objc.o)`
