# Research: sources/llvm-project/lld/test/MachO/weak-header-flags.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-readobj, FileCheck, split-file, rm.
- Symbols/directives/data keys: .globl _foo, .weak_definition _foo, _foo, .globl _main, _main, .weak_definition _weak_local, _weak_local, .globl _main, _foo.
- FileCheck/check prefixes: WEAK-BINDS-ONLY, WEAK-BINDS-ONLY-NOT, WEAK-DEFINES-AND-BINDS, WEAK-DEFINES-ONLY, WEAK-DEFINES-ONLY-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libweak-defines.s -o %t/libweak-defines.o; %lld -dylib %t/libweak-defines.o -o %t/libweak-defines.dylib; llvm-readobj --file-headers %t/libweak-defines.dylib | FileCheck %s --check-prefix=WEAK-DEFINES-AND-BINDS; ... (10 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-readobj, FileCheck, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 10 RUN directive(s).
- FileCheck evidence: 6 representative local check line(s), prefixes WEAK-BINDS-ONLY, WEAK-BINDS-ONLY-NOT, WEAK-DEFINES-AND-BINDS, WEAK-DEFINES-ONLY, WEAK-DEFINES-ONLY-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 52 lines.
- Split-file markers: #--- libweak-defines.s, #--- binds-to-weak.s, #--- overrides-weak.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libweak-defines.s -o %t/libweak-defines.o; %lld -dylib %t/libweak-defines.o -o %t/libweak-defines.dylib; llvm-readobj --file-headers %t/libweak-defines.dylib | FileCheck %s --check-prefix=WEAK-DEFINES-AND-BINDS; ... (10 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `.weak_definition _foo`
  - `_foo`
  - `.globl _main`
  - `_main`
  - `.weak_definition _weak_local`
  - `_weak_local`
  - `.globl _main, _foo`
- Representative checks:
  - `WEAK-DEFINES-AND-BINDS: MH_BINDS_TO_WEAK`
  - `WEAK-DEFINES-AND-BINDS: MH_WEAK_DEFINES`
  - `WEAK-BINDS-ONLY-NOT: MH_WEAK_DEFINES`
  - `WEAK-BINDS-ONLY: MH_BINDS_TO_WEAK`
  - `WEAK-DEFINES-ONLY-NOT: MH_BINDS_TO_WEAK`
  - `WEAK-DEFINES-ONLY: MH_WEAK_DEFINES`
