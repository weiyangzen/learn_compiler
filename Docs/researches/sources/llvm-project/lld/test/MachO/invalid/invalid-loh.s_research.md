# Research: sources/llvm-project/lld/test/MachO/invalid/invalid-loh.s
## Purpose
This file is a Mach-O lld lit test covering invalid linker optimization hint diagnostics. It acts as a negative diagnostic regression test across arm64-apple-darwin, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-p`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-arch`.
- Symbols/data labels that shape assertions include `_main`, `_target`, `_foo`.

## Control Flow
- The lit script executes 3 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (1 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- No dependencies beyond the lit substitutions and LLVM command-line tools are visible in this source file.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `not`, `mkdir`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-p`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-arch`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 1 `CHECK`/prefixed assertion line(s).
- Source size is 21 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
