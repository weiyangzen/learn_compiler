# Research: sources/llvm-project/lld/test/MachO/compression-order-sections.s
## Purpose
This file is a Mach-O lld lit test covering compression order sections. It acts as a positive behavior regression test across arm64-apple-darwin, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-arch`, `-e`, `--bp-compression-sort-section=`, `--verbose-bp-section-orderer`, `--check-prefix=WILDCARD`, `--check-prefix=TWO-GLOBS`, `--bp-compression-sort=both`, `--check-prefix=LEGACY-BOTH`, `--bp-compression-sort=function`, `--check-prefix=LEGACY-FUNCTION`, ... .
- Mach-O sections named in the fixture include `__DATA`, `__TEXT`, `__DATA__custom`.
- Symbols/data labels that shape assertions include `_main`, `_DATA`, `_TEXT`, `_DATA__custom`, `_custom`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 29 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `a.s`, `b.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `split-file`.
- Link actions: 8 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-arch`, `-e`, `--bp-compression-sort-section=`, `--verbose-bp-section-orderer`, `--check-prefix=WILDCARD`, `--check-prefix=TWO-GLOBS`, `--bp-compression-sort=both`, `--check-prefix=LEGACY-BOTH`, `--bp-compression-sort=function`, `--check-prefix=LEGACY-FUNCTION`, `--bp-compression-sort=data`, `--check-prefix=LEGACY-DATA`.
- Validation is FileCheck-driven in 8 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 112 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
