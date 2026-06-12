# Research: sources/llvm-project/lld/test/MachO/icf.s
## Purpose
This file is a Mach-O lld lit test covering identical code folding. It acts as a positive behavior regression test across x86_64-apple-darwin19.0.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-lSystem`, `--icf=all`, `-d`, `--syms`, `--dwarf=frames`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_TEXT`, `_text`, `_abs1a_ref`, `_abs1b_ref`, `_abs1a_ref_with_addend`, `_abs1b_ref_with_addend`, `_abs2_ref`, `_not_abs_ref`, `_dylib_ref_1`, `_dylib_ref_2`, `_dylib_ref_3`, `_dylib_ref_4`, `_alt`, `_with_alt_entry`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 5 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `abs.s`, `main.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (79 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-lSystem`, `--icf=all`, `-d`, `--syms`, `--dwarf=frames`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 79 `CHECK`/prefixed assertion line(s).
- Source size is 388 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
