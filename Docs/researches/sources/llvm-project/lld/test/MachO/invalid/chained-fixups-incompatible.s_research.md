# Research: sources/llvm-project/lld/test/MachO/invalid/chained-fixups-incompatible.s
## Purpose
This file is a Mach-O lld lit test covering chained-fixup incompatible option diagnostics. It acts as a negative diagnostic regression test across x86_64-apple-darwin, arm64_32-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-no_pie`, `-fixup_chains`, `--check-prefix=NO-PIE`, `-triple=arm64_32-apple-darwin`, `--check-prefix=ARCH`.
- Symbols/data labels that shape assertions include `_main`.

## Control Flow
- The lit script executes 6 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to chained fixup emission constraints.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `not`.
- Link actions: 2 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-no_pie`, `-fixup_chains`, `--check-prefix=NO-PIE`, `-triple=arm64_32-apple-darwin`, `--check-prefix=ARCH`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 16 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
