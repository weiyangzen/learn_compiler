# Research: sources/llvm-project/lld/test/MachO/threads.s

## Purpose
This Mach-O lit test covers Mach-O thread-count option behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, FileCheck, not.
- Symbols/directives/data keys: .globl _main, _main.
- FileCheck/check prefixes: CHECK.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld --threads=1 %t.o -o /dev/null; %lld --threads=2 %t.o -o /dev/null; not %lld --threads=all %t.o -o /dev/null 2>&1 | FileCheck %s -DN=all; ... (6 RUN directives total)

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
- Run with lit; this file has 6 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 17 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld --threads=1 %t.o -o /dev/null; %lld --threads=2 %t.o -o /dev/null; not %lld --threads=all %t.o -o /dev/null 2>&1 | FileCheck %s -DN=all; ... (6 RUN directives total)
- Representative symbols/data:
  - `.globl _main`
  - `_main`
- Representative checks:
  - `CHECK: error: --threads=: expected a positive integer, but got '[[N]]'`
