# Research: sources/llvm-project/lld/test/MachO/invalid/invalid-lto-object-path.ll
## Purpose
This file is a Mach-O lld lit test covering invalid LTO object path diagnostics. It acts as a negative diagnostic regression test, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-o`, `-object_path_lto`, `--check-prefix=READONLY`, `-DDIR=`, `-module-summary`, `--check-prefix=MULTIPLE`.

## Control Flow
- The lit script executes 7 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- assembles LLVM IR bitcode with `llvm-as`.
- uses `opt` to produce summary bitcode.

## Integration Points
- connects to LTO temporary object path handling.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `FileCheck`, `llvm-as`, `opt`, `not`, `chmod`, `mkdir`.
- Link actions: 2 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-o`, `-object_path_lto`, `--check-prefix=READONLY`, `-DDIR=`, `-module-summary`, `--check-prefix=MULTIPLE`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 27 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
