# Research: sources/llvm-project/lld/test/MachO/weak-definition-in-main-file.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-ar, FileCheck, split-file, rm.
- Symbols/directives/data keys: .globl __baz, __baz, .section __TEXT,weak, .weak_definition __foo, .globl __foo, __foo, .globl _main, _main.
- FileCheck/check prefixes: PREFER-DIRECT-OBJECT-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weakfoo.s -o %t/weakfoo.o; llvm-ar --format=darwin rcs %t/weakfoo.a %t/weakfoo.o; ... (6 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, llvm-ar, FileCheck, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 6 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes PREFER-DIRECT-OBJECT-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 45 lines.
- Split-file markers: #--- weakfoo.s, #--- test.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weakfoo.s -o %t/weakfoo.o; llvm-ar --format=darwin rcs %t/weakfoo.a %t/weakfoo.o; ... (6 RUN directives total)
- Representative symbols/data:
  - `.globl __baz`
  - `__baz`
  - `.section __TEXT,weak`
  - `.weak_definition __foo`
  - `.globl __foo`
  - `__foo`
  - `.globl _main`
  - `_main`
- Representative checks:
  - `PREFER-DIRECT-OBJECT-NOT: O __TEXT,weak __foo`
