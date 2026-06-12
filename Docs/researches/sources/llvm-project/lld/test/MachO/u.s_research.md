# Research: sources/llvm-project/lld/test/MachO/u.s

## Purpose
This Mach-O lit test covers Mach-O lld behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-ar, FileCheck, not, split-file, rm.
- Symbols/directives/data keys: .globl _foo, _foo, .globl _main, _main.
- FileCheck/check prefixes: DYN, FOO, UNDEF, UNDEF-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s; llvm-ar csr %t/lib.a %t/foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/main.o %t/main.s; ... (9 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, llvm-ar, FileCheck, not, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 9 RUN directive(s).
- FileCheck evidence: 5 representative local check line(s), prefixes DYN, FOO, UNDEF, UNDEF-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 37 lines.
- Split-file markers: #--- foo.s, #--- main.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/foo.o %t/foo.s; llvm-ar csr %t/lib.a %t/foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/main.o %t/main.s; ... (9 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `_foo`
  - `.globl _main`
  - `_main`
- Representative checks:
  - `FOO: _foo forced load of {{.+}}lib.a(foo.o)`
  - `UNDEF: error: undefined symbol: _asdf`
  - `UNDEF-NEXT: >>> referenced by -u`
  - `UNDEF: error: undefined symbol: _fdsa`
  - `DYN: *UND* _asdf`
