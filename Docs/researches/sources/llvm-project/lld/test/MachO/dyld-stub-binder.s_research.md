# Research: sources/llvm-project/lld/test/MachO/dyld-stub-binder.s
## Purpose
This file is a Mach-O lld lit test covering dyld_stub_binder lookup and linking. It acts as a negative diagnostic regression test across arm64-apple-darwin, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-arch`, `-dylib`, `-m`, `--check-prefix=NOSTUB`, `-lSystem`, `--check-prefix=STUB`, `-no_fixup_chains`, `--check-prefix=MISSINGSTUB`, `-undefined`, `--check-prefix=DYNSTUB`, ... .
- Symbols/data labels that shape assertions include `_foo`, `_bar`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 25 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `foo.s`, `bar.s`, `test.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `split-file`, `not`.
- Link actions: 3 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-arch`, `-dylib`, `-m`, `--check-prefix=NOSTUB`, `-lSystem`, `--check-prefix=STUB`, `-no_fixup_chains`, `--check-prefix=MISSINGSTUB`, `-undefined`, `--check-prefix=DYNSTUB`, `-U`.
- Validation is FileCheck-driven in 8 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 66 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
