# Research: sources/llvm-project/lld/test/MachO/fatal-warnings.s
## Purpose
This file is a Mach-O lld lit test covering fatal warning option behavior. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-single_module`, `-check-prefix=WARNING`, `-fatal_warnings`, `-check-prefix=ERROR`, `-w`, `--check-prefix=ERROR`.
- Symbols/data labels that shape assertions include `_main`.

## Control Flow
- The lit script executes 10 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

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
- Toolchain exercised: `%no-fatal-warnings-lld`, `llvm-mc`, `FileCheck`, `not`.
- Link actions: 4 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-single_module`, `-check-prefix=WARNING`, `-fatal_warnings`, `-check-prefix=ERROR`, `-w`, `--check-prefix=ERROR`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 19 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
