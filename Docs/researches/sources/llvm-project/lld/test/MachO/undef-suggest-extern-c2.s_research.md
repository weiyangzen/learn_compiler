# Research: sources/llvm-project/lld/test/MachO/undef-suggest-extern-c2.s

## Purpose
This Mach-O lit test covers undefined-symbol diagnostics, spelling corrections, and C++/C hints. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, FileCheck, not.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-macos %s -o %t.o; echo '.globl __Z3fooi; __Z3fooi:' | llvm-mc -filetype=obj -triple=x86_64-apple-macos - -o %t1.o; not %lld %t.o %t1.o -demangle -o /dev/null 2>&1 | FileCheck %s; echo '__Z3fooi: call _foo' | llvm-mc -filetype=obj -triple=x86_64-apple-macos - -o %t2.o; ... (7 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, FileCheck, not.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Undefined-symbol tests depend on both linker policy and diagnostic wording/hints.

## Test/Build Signals
- Run with lit; this file has 7 RUN directive(s).
- FileCheck evidence: 3 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 22 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-macos %s -o %t.o; echo '.globl __Z3fooi; __Z3fooi:' | llvm-mc -filetype=obj -triple=x86_64-apple-macos - -o %t1.o; not %lld %t.o %t1.o -demangle -o /dev/null 2>&1 | FileCheck %s; echo '__Z3fooi: call _foo' | llvm-mc -filetype=obj -triple=x86_64-apple-macos - -o %t2.o; ... (7 RUN directives total)
- Representative symbols/data:
  - No obvious local labels/symbol directives were detected.
- Representative checks:
  - `CHECK: error: undefined symbol: foo`
  - `CHECK-NEXT: >>> referenced by {{.*}}`
  - `CHECK-NEXT: >>> did you mean to declare foo(int) as extern "C"?`
