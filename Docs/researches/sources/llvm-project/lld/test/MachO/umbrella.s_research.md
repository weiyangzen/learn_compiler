# Research: sources/llvm-project/lld/test/MachO/umbrella.s

## Purpose
This Mach-O lit test covers umbrella framework or dylib metadata. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-otool, FileCheck, not, sed.
- Symbols/directives/data keys: .globl __Z3foo, __Z3foo.
- FileCheck/check prefixes: CHECK, CHECK-NEXT, WARN.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t.o %s; %lld -dylib -o %t.dylib -umbrella umbrella.dylib %t.o; llvm-otool -lv %t.dylib | FileCheck %s; %no-fatal-warnings-lld -bundle -o %t.so -umbrella umbrella.dylib %t.o   2>&1 | FileCheck --check-prefix=WARN %s; ... (5 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-otool, FileCheck, not, sed.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 5 RUN directive(s).
- FileCheck evidence: 4 representative local check line(s), prefixes CHECK, CHECK-NEXT, WARN.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 19 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t.o %s; %lld -dylib -o %t.dylib -umbrella umbrella.dylib %t.o; llvm-otool -lv %t.dylib | FileCheck %s; %no-fatal-warnings-lld -bundle -o %t.so -umbrella umbrella.dylib %t.o   2>&1 | FileCheck --check-prefix=WARN %s; ... (5 RUN directives total)
- Representative symbols/data:
  - `.globl __Z3foo`
  - `__Z3foo`
- Representative checks:
  - `WARN: warning: -umbrella used, but not creating dylib`
  - `CHECK: cmd LC_SUB_FRAMEWORK`
  - `CHECK-NEXT: cmdsize 32`
  - `CHECK-NEXT: umbrella umbrella.dylib (offset 12)`
