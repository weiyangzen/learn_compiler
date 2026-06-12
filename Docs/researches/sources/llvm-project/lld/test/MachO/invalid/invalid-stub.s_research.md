# Research: sources/llvm-project/lld/test/MachO/invalid/invalid-stub.s
## Purpose
This file is a Mach-O lld lit test covering invalid TBD stub diagnostics. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-p`, `-filetype`, `-triple`, `-o`, `-L`, `-linvalidYAML`, `-DDIR=`, `-F`, `-framework`, `--check-prefix=CHECK-FRAMEWORK`.
- Symbols/data labels that shape assertions include `_main`.

## Control Flow
- The lit script executes 7 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (3 check line(s)) pin the observable contract; prefixes include `CHECK-FRAMEWORK`.

## Dependencies
- exercises framework lookup or framework load commands.

## Integration Points
- connects to framework search path resolution and implicit load handling.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `not`, `echo`, `mkdir`, `cp`.
- Link actions: 2 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-p`, `-filetype`, `-triple`, `-o`, `-L`, `-linvalidYAML`, `-DDIR=`, `-F`, `-framework`, `--check-prefix=CHECK-FRAMEWORK`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- Expected output is encoded in 3 `CHECK`/prefixed assertion line(s).
- Source size is 14 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
