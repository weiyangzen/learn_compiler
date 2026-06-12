# Research: sources/llvm-project/lld/test/MachO/weak-definition-direct-fetch.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-nm, llvm-objdump, llvm-ar, FileCheck, not, split-file, diff, rm, cat.
- Symbols/directives/data keys: .globl _foo, .section __TEXT,nonweak, _foo, .weak_definition _foo, .section __TEXT,weak, .globl _main, _main, .weak_reference _foo.
- FileCheck/check prefixes: NO-SYM-NOT, NOSYM, PREFER-NONWEAK-DYLIB, PREFER-NONWEAK-OBJECT, PREFER-WEAK-OBJECT, WEAK-DYLIB-CHECK.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/refs-foo.s -o %t/refs-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-refs-foo.s -o %t/weak-refs-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/foo.s -o %t/foo.o; ... (70 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-nm, llvm-objdump, llvm-ar, FileCheck, not, split-file, diff, rm, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 70 RUN directive(s).
- FileCheck evidence: 6 representative local check line(s), prefixes NO-SYM-NOT, NOSYM, PREFER-NONWEAK-DYLIB, PREFER-NONWEAK-OBJECT, PREFER-WEAK-OBJECT, WEAK-DYLIB-CHECK.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 147 lines.
- Split-file markers: #--- foo.s, #--- weakfoo.s, #--- refs-foo.s, #--- weak-refs-foo.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/refs-foo.s -o %t/refs-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-refs-foo.s -o %t/weak-refs-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/foo.s -o %t/foo.o; ... (70 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `.section __TEXT,nonweak`
  - `_foo`
  - `.weak_definition _foo`
  - `.section __TEXT,weak`
  - `.globl _main`
  - `_main`
  - `.weak_reference _foo`
- Representative checks:
  - `WEAK-DYLIB-CHECK: _foo [weak_def]`
  - `NOSYM: no symbols`
  - `PREFER-NONWEAK-DYLIB: __DATA __la_symbol_ptr 0x{{[0-9a-f]+}} libfoo _foo`
  - `PREFER-WEAK-OBJECT: O __TEXT,weak _foo`
  - `PREFER-NONWEAK-OBJECT: O __TEXT,nonweak _foo`
  - `NO-SYM-NOT: _foo`
