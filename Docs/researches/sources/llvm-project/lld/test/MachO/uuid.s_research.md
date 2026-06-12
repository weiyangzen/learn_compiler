# Research: sources/llvm-project/lld/test/MachO/uuid.s

## Purpose
This Mach-O lit test covers Mach-O UUID load-command behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, FileCheck, not, rm, mkdir, sed, llvm-dwarfdump.
- Symbols/directives/data keys: .globl _main, _main.
- FileCheck/check prefixes: CHECK.
- Feature annotations: REQUIRES: x86; UNSUPPORTED: system-windows.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t && mkdir -p %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t/test.o; %lld -lSystem %t/test.o -o %t/a; %lld -lSystem %t/test.o -o %t/b; ... (14 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, FileCheck, not, rm, mkdir, sed, llvm-dwarfdump.
- Lit constraints: REQUIRES: x86; UNSUPPORTED: system-windows.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 14 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 28 lines.
- Command summary: rm -rf %t && mkdir -p %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t/test.o; %lld -lSystem %t/test.o -o %t/a; %lld -lSystem %t/test.o -o %t/b; ... (14 RUN directives total)
- Representative symbols/data:
  - `.globl _main`
  - `_main`
- Representative checks:
  - `CHECK: 4C4C44{{([[:xdigit:]]{2})}}-5555-{{([[:xdigit:]]{4})}}-A1{{([[:xdigit:]]{2})}}-{{([[:xdigit:]]{12})}}`
