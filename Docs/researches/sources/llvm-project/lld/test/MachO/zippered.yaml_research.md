# Research: sources/llvm-project/lld/test/MachO/zippered.yaml

## Purpose
This Mach-O lit test covers zippered macOS/macCatalyst platform compatibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, %no-arg-lld, llvm-mc, llvm-otool, yaml2obj, FileCheck, not, diff, rm, mkdir, cat.
- Symbols/directives/data keys: FileHeader, LoadCommands, dylib, Tools.
- FileCheck/check prefixes: CAT, CHECK, INCOMPATIBLE, ZIPPERED, ZIPPERED-EXE, ZIPPERED-NEXT, ZIPPERED-OLD, ZIPPERED-OLD-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; mkdir %t; yaml2obj %s > %t/test.dylib; echo "" | llvm-mc -filetype=obj -triple=x86_64-apple-macos10.15 -o %t/test_macos.o; echo "" | llvm-mc -filetype=obj -triple=x86_64-apple-ios13.15.0-macabi -o %t/test_maccatalyst.o; ... (16 RUN directives total)

## Dependencies
- Tooling: %lld, %no-arg-lld, llvm-mc, llvm-otool, yaml2obj, FileCheck, not, diff, rm, mkdir, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.
- YAML object records are consumed by `yaml2obj` or produced/checked with `obj2yaml`.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 16 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CAT, CHECK, INCOMPATIBLE, ZIPPERED, ZIPPERED-EXE, ZIPPERED-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 115 lines.
- Command summary: rm -rf %t; mkdir %t; yaml2obj %s > %t/test.dylib; echo "" | llvm-mc -filetype=obj -triple=x86_64-apple-macos10.15 -o %t/test_macos.o; echo "" | llvm-mc -filetype=obj -triple=x86_64-apple-ios13.15.0-macabi -o %t/test_maccatalyst.o; ... (16 RUN directives total)
- Representative symbols/data:
  - `FileHeader`
  - `LoadCommands`
  - `dylib`
  - `Tools`
- Representative checks:
  - `INCOMPATIBLE: System/Library/Frameworks{{[\\/]}}MacOnly.framework{{[\\/]}}MacOnly.tbd(MacOnly.dylib) is incompatible with x86_64 (macCatalyst13.15.0)`
  - `CHECK: test.dylib has platform macOS/macCatalyst, which is different from target platform iOS`
  - `ZIPPERED: cmd LC_BUILD_VERSION`
  - `ZIPPERED-NEXT: cmdsize`
  - `ZIPPERED-NEXT: platform 1`
  - `ZIPPERED-NEXT: sdk 13.0`
