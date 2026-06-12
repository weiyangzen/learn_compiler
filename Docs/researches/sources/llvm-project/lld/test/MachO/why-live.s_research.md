# Research: sources/llvm-project/lld/test/MachO/why-live.s

## Purpose
This Mach-O lit test covers Mach-O `--why-live` liveness diagnostics. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, FileCheck, not.
- Symbols/directives/data keys: _foo, _bar, _baz, _quux, .globl _main, _main, .globl _abs, .section __TEXT,support,regular,live_support, _support, _support_refs_dylib_fun.
- FileCheck/check prefixes: CHECK, CHECK-EMPTY, CHECK-NEXT, CHECK-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-macos %s -o %t.o; %lld -lSystem -dead_strip -why_live _foo -why_live _undef -U _undef   -why_live _support -why_live _support_refs_dylib_fun   -why_live _abs %t.o -o /dev/null 2>&1 | FileCheck %s

## Dependencies
- Tooling: %lld, llvm-mc, FileCheck, not.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 2 RUN directive(s).
- FileCheck evidence: 9 representative local check line(s), prefixes CHECK, CHECK-EMPTY, CHECK-NEXT, CHECK-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 65 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-macos %s -o %t.o; %lld -lSystem -dead_strip -why_live _foo -why_live _undef -U _undef   -why_live _support -why_live _support_refs_dylib_fun   -why_live _abs %t.o -o /dev/null 2>&1 | FileCheck %s
- Representative symbols/data:
  - `_foo`
  - `_bar`
  - `_baz`
  - `_quux`
  - `.globl _main`
  - `_main`
  - `.globl _abs`
  - `.section __TEXT,support,regular,live_support`
  - `_support`
  - `_support_refs_dylib_fun`
- Representative checks:
  - `CHECK-NOT: _abs`
  - `CHECK: _foo from {{.*}}why-live.s.tmp.o`
  - `CHECK-NEXT: _quux from {{.*}}why-live.s.tmp.o`
  - `CHECK-NEXT: _undef from {{.*}}why-live.s.tmp.o`
  - `CHECK-NEXT: _main from {{.*}}why-live.s.tmp.o`
  - `CHECK-NEXT: _support_refs_dylib_fun from {{.*}}why-live.s.tmp.o`
