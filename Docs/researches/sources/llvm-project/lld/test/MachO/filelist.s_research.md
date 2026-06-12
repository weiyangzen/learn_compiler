# Research: sources/llvm-project/lld/test/MachO/filelist.s
## Purpose
This file is a Mach-O lld lit test covering filelist input expansion and validation. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-filelist`, `--syms`, `--check-prefix=FIRST`, `--check-prefix=SECOND`.
- Mach-O sections named in the fixture include `__TEXT`.
- Symbols/data labels that shape assertions include `_TEXT`, `_foo`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 23 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `first.s`, `second.s`, `test.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to response/filelist expansion before input parsing.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `echo`, `cd`.
- Link actions: 6 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-filelist`, `--syms`, `--check-prefix=FIRST`, `--check-prefix=SECOND`.
- Validation is FileCheck-driven in 6 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 52 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
