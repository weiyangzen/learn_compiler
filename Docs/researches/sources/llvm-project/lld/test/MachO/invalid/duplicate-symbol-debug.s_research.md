# Research: sources/llvm-project/lld/test/MachO/invalid/duplicate-symbol-debug.s
## Purpose
This file is a Mach-O lld lit test covering duplicate symbol diagnostics with debug info. It acts as a negative diagnostic regression test across arm64-apple-darwin, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-dylib`, `-arch`, `-DFILE_1=`, `-DFILE_2=`.
- Mach-O sections named in the fixture include `__DWARF`.
- Symbols/data labels that shape assertions include `_foo`, `_DWARF`, `_debug_abbrev`, `_debug_info`, `_debug_line`.

## Control Flow
- The lit script executes 3 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (5 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- No dependencies beyond the lit substitutions and LLVM command-line tools are visible in this source file.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `not`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-dylib`, `-arch`, `-DFILE_1=`, `-DFILE_2=`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 5 `CHECK`/prefixed assertion line(s).
- Source size is 43 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
