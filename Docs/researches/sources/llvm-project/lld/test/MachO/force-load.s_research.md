# Research: sources/llvm-project/lld/test/MachO/force-load.s
## Purpose
This file is a Mach-O lld lit test covering archive force-load behavior. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-force_load`, `--syms`, `--check-prefix=FORCE-LOAD-FIRST`, `--check-prefix=FORCE-LOAD-SECOND`, `--check-prefix=REGULAR-THEN-FORCE`, `--check-prefix=FORCE-THEN-REGULAR`, `--check-prefix=DUP`, `--check-prefix=TWICE`, `--format=darwin`, ... .
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_TEXT`, `_foo`, `_bar`, `_baz`, `_text`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 23 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `archive-foo.s`, `archive-baz.s`, `foo.s`, `test.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- builds archive inputs with `llvm-ar`.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `llvm-ar`, `not`, `cd`.
- Link actions: 8 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-force_load`, `--syms`, `--check-prefix=FORCE-LOAD-FIRST`, `--check-prefix=FORCE-LOAD-SECOND`, `--check-prefix=REGULAR-THEN-FORCE`, `--check-prefix=FORCE-THEN-REGULAR`, `--check-prefix=DUP`, `--check-prefix=TWICE`, `--format=darwin`, `--macho`, `--check-prefix=EMPTY`.
- Validation is FileCheck-driven in 7 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 72 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
