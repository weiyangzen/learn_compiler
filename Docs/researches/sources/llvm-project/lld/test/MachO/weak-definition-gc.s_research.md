# Research: sources/llvm-project/lld/test/MachO/weak-definition-gc.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-otool, yaml2obj, FileCheck, not, split-file, rm, cat, sed.
- Symbols/directives/data keys: .globl _foo, _bar, .weak_definition _foo, _bar, _foo, _bar, .section __TEXT,__text,regular,pure_instructions, .globl _foo, .weak_definition _foo, .section __TEXT,__gcc_except_tab, Lexception, .globl _main, _ref, _main, .weak_definition _bar, .globl _ref, _ref, ... .
- FileCheck/check prefixes: ALIGN, ALIGN-NEXT, ALIGN2-NEXT, ALIGN3-NEXT, MIXED, MIXED-NEXT, MIXED-UNWIND, MIXED-UNWIND-NOT, NO-UNWIND, NO-UNWIND-NOT, ONE-UNWIND, ONE-UNWIND-NOT, ... .
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-sub.s -o %t/weak-sub.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-nosub.s -o %t/weak-nosub.o; %lld -dylib -o %t/out.dylib %t/weak-sub.o %t/weak-sub.o; ... (37 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, llvm-otool, yaml2obj, FileCheck, not, split-file, rm, cat, sed.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 37 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes ALIGN, ALIGN-NEXT, ALIGN2-NEXT, ALIGN3-NEXT, MIXED, MIXED-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 480 lines.
- Split-file markers: #--- weak-sub.s, #--- weak-nosub.s, #--- weak-sub-lsda.s, #--- weak-sub-alt.s, #--- weak-sub-alt2.s, #--- weak-aligned-1.s, #--- weak-aligned-2.s, #--- weak-def.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-sub.s -o %t/weak-sub.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-nosub.s -o %t/weak-nosub.o; %lld -dylib -o %t/out.dylib %t/weak-sub.o %t/weak-sub.o; ... (37 RUN directives total)
- Representative symbols/data:
  - `.globl _foo, _bar`
  - `.weak_definition _foo, _bar`
  - `_foo`
  - `_bar`
  - `.section __TEXT,__text,regular,pure_instructions`
  - `.globl _foo`
  - `.weak_definition _foo`
  - `.section __TEXT,__gcc_except_tab`
  - `Lexception`
  - `.globl _main, _ref`
- Representative checks:
  - `SUB: _foo`
  - `SUB-NEXT: retq`
  - `SUB-NOT: retq`
  - `SUB: _bar`
  - `ONE-UNWIND: SYMBOL TABLE:`
  - `ONE-UNWIND-NOT: __TEXT,__text _foo`
