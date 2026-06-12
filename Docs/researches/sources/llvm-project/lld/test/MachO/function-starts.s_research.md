# Research: sources/llvm-project/lld/test/MachO/function-starts.s
## Purpose
This file is a Mach-O lld lit test covering LC_FUNCTION_STARTS emission. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `--syms`, `--macho`, `--function-starts`, `--check-prefix=BASIC`, `--check-prefix=ALIAS`, `-no_function_starts`, `--check-prefix=NO-FUNCTION-STARTS`, `-function_starts`, `--check-prefix=LOCAL`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_TEXT`, `_text`, `_main`, `_f1`, `_f2`, `_foo`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 22 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `basic.s`, `alias.s`, `local.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`.
- Link actions: 5 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `--syms`, `--macho`, `--function-starts`, `--check-prefix=BASIC`, `--check-prefix=ALIAS`, `-no_function_starts`, `--check-prefix=NO-FUNCTION-STARTS`, `-function_starts`, `--check-prefix=LOCAL`.
- Validation is FileCheck-driven in 5 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 91 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
