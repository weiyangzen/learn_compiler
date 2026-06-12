# Research: sources/llvm-project/lld/test/MachO/invalid/incompatible-arch.s
## Purpose
This file is a Mach-O lld lit test covering incompatible architecture diagnostics. It acts as a negative diagnostic regression test across arm64-apple-darwin, x86_64-apple-darwin, x86_64, arm64, x86_64-apple-macos10.15.0, x86_64-apple-ios14.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-p`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-triple=x86_64-apple-darwin`, `-arch`, `-lSystem`, `-arch_errors_fatal`, `-DFILE=`, `--check-prefix=CHECK-ERROR`, `--check-prefix=CHECK-WARNING`, `-dylib`, `-platform_version`, ... .
- Symbols/data labels that shape assertions include `_main`.

## Control Flow
- The lit script executes 26 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (4 check line(s)) pin the observable contract; prefixes include `CHECK-ERROR`, `CHECK-WARNING`, `DYLIB-PLAT`, `DYLIB-VERSION`, `OBJ-PLAT`, `OBJ-VERSION`, `CROSS-SIM`, `CROSS-SIM2`.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `%no-fatal-warnings-lld`, `llvm-mc`, `FileCheck`, `not`, `mkdir`.
- Link actions: 8 linker invocations, including 5 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-p`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-triple=x86_64-apple-darwin`, `-arch`, `-lSystem`, `-arch_errors_fatal`, `-DFILE=`, `--check-prefix=CHECK-ERROR`, `--check-prefix=CHECK-WARNING`, `-dylib`, `-platform_version`, `--check-prefix=DYLIB-PLAT`, `--check-prefix=DYLIB-VERSION`.
- Validation is FileCheck-driven in 8 pipeline step(s).
- Expected output is encoded in 4 `CHECK`/prefixed assertion line(s).
- Source size is 53 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
