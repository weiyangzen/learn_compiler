# Research: sources/llvm-project/lld/test/MachO/fat-arch.s
## Purpose
This file is a Mach-O lld lit test covering fat archive/object architecture selection. It acts as a negative diagnostic regression test across i386-apple-darwin, x86_64-apple-darwin, arm64-apple-macos11.0, arm64, x86_64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=i386-apple-darwin`, `-o`, `-triple=x86_64-apple-darwin`, `-triple=arm64-apple-macos11`, `-create`, `-DFILE=`, `-arch`, `--check-prefix=CHECK-FAT`, `-bundle_loader`, `-bundle`, `-h`, `-f`, `--check-prefix=CPU-SUB`.
- Symbols/data labels that shape assertions include `_main`.

## Control Flow
- The lit script executes 17 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (3 check line(s)) pin the observable contract; prefixes include `CHECK-FAT`, `CPU-SUB`.

## Dependencies
- builds or selects universal/fat inputs with `llvm-lipo`.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `%no-fatal-warnings-lld`, `llvm-mc`, `llvm-otool`, `FileCheck`, `llvm-lipo`, `not`.
- Link actions: 6 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=i386-apple-darwin`, `-o`, `-triple=x86_64-apple-darwin`, `-triple=arm64-apple-macos11`, `-create`, `-DFILE=`, `-arch`, `--check-prefix=CHECK-FAT`, `-bundle_loader`, `-bundle`, `-h`, `-f`, `--check-prefix=CPU-SUB`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- Expected output is encoded in 3 `CHECK`/prefixed assertion line(s).
- Source size is 45 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
