# Research: sources/llvm-project/lld/test/MachO/invalid/duplicate-symbol.s
## Purpose
This file is a Mach-O lld lit test covering duplicate symbol diagnostics. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-DNAME=__ZN1a1bL3fooE`, `-DFILE_1=`, `-DFILE_2=`, `-demangle`, `-DNAME=`.
- Symbols/data labels that shape assertions include `_ZN1a1bL3fooE`.

## Control Flow
- The lit script executes 6 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (3 check line(s)) pin the observable contract; prefixes include `CHECK`.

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
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `not`.
- Link actions: 4 linker invocations, including 4 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-DNAME=__ZN1a1bL3fooE`, `-DFILE_1=`, `-DFILE_2=`, `-demangle`, `-DNAME=`.
- Validation is FileCheck-driven in 4 pipeline step(s).
- Expected output is encoded in 3 `CHECK`/prefixed assertion line(s).
- Source size is 17 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
