# Research: sources/llvm-project/lld/test/MachO/treat-undef-sym.s

## Purpose
This Mach-O lit test covers Mach-O undefined-symbol treatment modes. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, not, split-file, rm.
- Symbols/directives/data keys: .globl _main, _main, _dead.
- FileCheck/check prefixes: BIND, ERROR, ERROR-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/live.s -o %t/live.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/dead.s -o %t/dead.o; not %lld -undefined bogus -o /dev/null %t/live.o 2>&1 |     FileCheck %s -check-prefix=UNKNOWN; ... (18 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, not, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Undefined-symbol tests depend on both linker policy and diagnostic wording/hints.

## Test/Build Signals
- Run with lit; this file has 18 RUN directive(s).
- FileCheck evidence: 4 representative local check line(s), prefixes BIND, ERROR, ERROR-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 71 lines.
- Split-file markers: #--- live.s, #--- dead.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/live.s -o %t/live.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos %t/dead.s -o %t/dead.o; not %lld -undefined bogus -o /dev/null %t/live.o 2>&1 |     FileCheck %s -check-prefix=UNKNOWN; ... (18 RUN directives total)
- Representative symbols/data:
  - `.globl _main`
  - `_main`
  - `_dead`
- Representative checks:
  - `ERROR: error: undefined symbol: _bar`
  - `ERROR-NEXT: >>> referenced by`
  - `BIND: Lazy bind table:`
  - `BIND: __DATA __la_symbol_ptr 0x{{[0-9a-f]*}} flat-namespace _bar`
