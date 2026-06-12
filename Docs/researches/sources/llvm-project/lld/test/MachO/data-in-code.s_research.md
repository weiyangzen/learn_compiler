# Research: sources/llvm-project/lld/test/MachO/data-in-code.s
## Purpose
This file is a Mach-O lld lit test covering Mach-O data-in-code entry generation and ordering. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-l`, `-Gv`, `-no_data_in_code_info`, `--check-prefix=OMIT`, `-data_in_code_info`.
- Mach-O sections named in the fixture include `__text`, `__TEXT`.
- Symbols/data labels that shape assertions include `_text`, `_TEXT`, `_StaticInit`, `_some_init_function`, `_main`, `_bar`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 13 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `foo.s`, `bar.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (14 check line(s)) pin the observable contract; prefixes include `OMIT`.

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
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-otool`, `FileCheck`, `split-file`.
- Link actions: 3 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-l`, `-Gv`, `-no_data_in_code_info`, `--check-prefix=OMIT`, `-data_in_code_info`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- Expected output is encoded in 14 `CHECK`/prefixed assertion line(s).
- Source size is 85 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
