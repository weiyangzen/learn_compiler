# Research: sources/llvm-project/lld/test/MachO/icf-options.s
## Purpose
This file is a Mach-O lld lit test covering ICF option parsing and diagnostics. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `--icf=all`, `--check-prefix=DIAG-EMPTY`, `--allow-empty`, `--icf=none`, `-no_deduplicate`, `--icf=safe`, `--icf=junk`, `--check-prefix=DIAG-JUNK`, `-d`, ... .
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_TEXT`, `_text`, `_main`, `_f1`, `_f2`.

## Control Flow
- The lit script executes 22 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`, `mkdir`.
- Link actions: 7 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `--icf=all`, `--check-prefix=DIAG-EMPTY`, `--allow-empty`, `--icf=none`, `-no_deduplicate`, `--icf=safe`, `--icf=junk`, `--check-prefix=DIAG-JUNK`, `-d`, `--syms`, `--check-prefix=FOLD`.
- Validation is FileCheck-driven in 13 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 68 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
