# Research: sources/llvm-project/lld/test/MachO/verify.ll

## Purpose
This Mach-O lit test covers Mach-O verifier diagnostics. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-as, FileCheck, not.
- Symbols/directives/data keys: entry, @_start, target triple.
- FileCheck/check prefixes: VERIFY.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-as %s -o %t.o; %lld -dylib %t.o -o %t2 --lto-debug-pass-manager 2>&1 | FileCheck %s --check-prefix=VERIFY; %lld -dylib %t.o -o %t2 --lto-debug-pass-manager --disable_verify 2>&1 | FileCheck %s --implicit-check-not=VerifierPass

## Dependencies
- Tooling: %lld, llvm-as, FileCheck, not.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 3 RUN directive(s).
- FileCheck evidence: 1 representative local check line(s), prefixes VERIFY.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 17 lines.
- Command summary: llvm-as %s -o %t.o; %lld -dylib %t.o -o %t2 --lto-debug-pass-manager 2>&1 | FileCheck %s --check-prefix=VERIFY; %lld -dylib %t.o -o %t2 --lto-debug-pass-manager --disable_verify 2>&1 | FileCheck %s --implicit-check-not=VerifierPass
- Representative symbols/data:
  - `entry`
  - `@_start`
  - `target triple`
- Representative checks:
  - `VERIFY: Running pass: VerifierPass`
