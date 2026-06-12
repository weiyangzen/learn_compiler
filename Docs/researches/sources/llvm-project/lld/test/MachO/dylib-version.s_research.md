# Research: sources/llvm-project/lld/test/MachO/dylib-version.s
## Purpose
This file is a Mach-O lld lit test covering dylib version option validation and load commands. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-compatibility_version`, `-current_version`, `--check-prefix=NEEDDYLIB`, `-execute`, `-bundle`, `-dylib`, `--check-prefix=MALFORMED`, `--check-prefix=BADMAJOR`, `--check-prefix=BADMINOR`, `--check-prefix=BADSUBMINOR`, `--macho`, ... .
- Symbols/data labels that shape assertions include `_foo`.

## Control Flow
- The lit script executes 25 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (6 check line(s)) pin the observable contract; prefixes include `NEEDDYLIB`, `MALFORMED`, `BADMAJOR`, `BADMINOR`, `BADSUBMINOR`.

## Dependencies
- No dependencies beyond the lit substitutions and LLVM command-line tools are visible in this source file.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`.
- Link actions: 8 linker invocations, including 7 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-compatibility_version`, `-current_version`, `--check-prefix=NEEDDYLIB`, `-execute`, `-bundle`, `-dylib`, `--check-prefix=MALFORMED`, `--check-prefix=BADMAJOR`, `--check-prefix=BADMINOR`, `--check-prefix=BADSUBMINOR`, `--macho`, `--all-headers`.
- Validation is FileCheck-driven in 8 pipeline step(s).
- Expected output is encoded in 6 `CHECK`/prefixed assertion line(s).
- Source size is 57 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
