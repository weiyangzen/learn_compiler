# Research: sources/llvm-project/lld/test/MachO/weak-definition-over-dysym.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-ar, FileCheck, split-file, rm.
- Symbols/directives/data keys: .globl _foo, _foo, .globl _foo, _bar, .section __TEXT,nonweak, _bar, .weak_definition _foo, .section __TEXT,weak, .globl _main, _main.
- FileCheck/check prefixes: PREFER-WEAK-OBJECT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libfoo.s -o %t/libfoo.o; %lld -dylib -install_name @executable_path/libfoo.dylib %t/libfoo.o -o %t/libfoo.dylib; ... (17 RUN directives total)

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
- Run with lit; this file has 17 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes PREFER-WEAK-OBJECT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 55 lines.
- Split-file markers: #--- libfoo.s, #--- foo.s, #--- weakfoo.s, #--- test.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libfoo.s -o %t/libfoo.o; %lld -dylib -install_name @executable_path/libfoo.dylib %t/libfoo.o -o %t/libfoo.dylib; ... (17 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `_foo`
  - `.globl _foo, _bar`
  - `.section __TEXT,nonweak`
  - `_bar`
  - `.weak_definition _foo`
  - `.section __TEXT,weak`
  - `.globl _main`
  - `_main`
- Representative checks:
  - `PREFER-WEAK-OBJECT: O __TEXT,weak _foo`
