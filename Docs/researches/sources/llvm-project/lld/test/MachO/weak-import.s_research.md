# Research: sources/llvm-project/lld/test/MachO/weak-import.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, split-file, rm.
- Symbols/directives/data keys: .globl _foo, _foo, .globl _bar, _bar, .weak_reference _foo, .quad _foo, .weak_reference _bar, .quad _bar, .weak_definition _foo, .globl _main, _main, .quad ___gxx_personality_v0.
- FileCheck/check prefixes: FOO, FOO-NEXT, SYS, SYS-NEXT, WEAK-FOO, WEAK-FOO-NEXT, WEAK-IMP, WEAK-REEXPORT, WEAK-SYS, WEAK-SYS-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-ref-only.s -o %t/weak-ref-only.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-ref-sub-library.s -o %t/weak-ref-sub-library.o; ... (25 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 25 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes FOO, FOO-NEXT, SYS, SYS-NEXT, WEAK-FOO, WEAK-FOO-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 95 lines.
- Split-file markers: #--- foo.s, #--- bar.s, #--- weak-ref-only.s, #--- weak-ref-sub-library.s, #--- mixed-ref.s, #--- test.s, #--- weak-reexport.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-ref-only.s -o %t/weak-ref-only.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/weak-ref-sub-library.s -o %t/weak-ref-sub-library.o; ... (25 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `_foo`
  - `.globl _bar`
  - `_bar`
  - `.weak_reference _foo`
  - `.quad _foo`
  - `.weak_reference _bar`
  - `.quad _bar`
  - `.weak_definition _foo`
  - `.globl _main`
- Representative checks:
  - `WEAK-SYS: cmd LC_LOAD_WEAK_DYLIB`
  - `WEAK-SYS-NEXT: cmdsize`
  - `WEAK-SYS-NEXT: name /usr/lib/libSystem.dylib`
  - `WEAK-SYS-NEXT: name /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation`
  - `SYS: cmd LC_LOAD_DYLIB`
  - `SYS-NEXT: cmdsize`
