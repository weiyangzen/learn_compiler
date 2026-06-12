# Research: sources/llvm-project/lld/test/MachO/invalid/invalid-fat-narch.s
## Purpose
This file is a Mach-O lld lit test covering invalid fat header nfat_arch diagnostics. It acts as a negative diagnostic regression test, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-o`, `-DFILE=`.

## Control Flow
- The lit script executes 3 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (1 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses YAML object descriptions converted by `yaml2obj`.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `FileCheck`, `yaml2obj`, `not`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-o`, `-DFILE=`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 1 `CHECK`/prefixed assertion line(s).
- Source size is 12 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
