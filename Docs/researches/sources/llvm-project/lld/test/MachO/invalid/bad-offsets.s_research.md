# Research: sources/llvm-project/lld/test/MachO/invalid/bad-offsets.s
## Purpose
This file is a Mach-O lld lit test covering invalid literal relocation offsets. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `--check-prefix=WORD`, `--check-prefix=CSTRING`.
- Mach-O sections named in the fixture include `__cstring`, `__TEXT`.
- Symbols/data labels that shape assertions include `_literal4`, `_cstring`, `_TEXT`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 5 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `word-literal.s`, `cstring.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to CStringSection merging, deduplication, tail-merging, and alignment code.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `split-file`, `not`.
- Link actions: 2 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `--check-prefix=WORD`, `--check-prefix=CSTRING`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 45 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
