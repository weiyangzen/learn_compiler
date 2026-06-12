# Research: sources/llvm-project/lld/test/MachO/icf-safe-thunks-dwarf.ll
## Purpose
This file is a Mach-O lld lit test covering safe-thunks ICF with DWARF debug info. It acts as a positive behavior regression test across arm64-apple-macos, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-O3`, `-o`, `-enable-machine-outliner=never`, `-mtriple`, `-addrsig`, `-arch`, `-lSystem`, `--icf=safe_thunks`, `-dylib`, `--verify`, `--check-prefix=VERIFY-DSYM`, `-s`, ... .
- Symbols/data labels that shape assertions include `_func_B`, `_func_C`, `_func_A`, `_take_func_addr`, `_func_D`, `_func_E`, `_func_F`, `_take_func_addr_b`, `_attribute__`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 15 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `a.cpp`, `b.cpp`, `gen`, `a.ll`, `b.ll`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- lowers LLVM IR to target object code with `llc`.
- uses `dsymutil` to verify debug information after linking.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `FileCheck`, `split-file`, `llc`, `dsymutil`.
- Link actions: 3 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-O3`, `-o`, `-enable-machine-outliner=never`, `-mtriple`, `-addrsig`, `-arch`, `-lSystem`, `--icf=safe_thunks`, `-dylib`, `--verify`, `--check-prefix=VERIFY-DSYM`, `-s`, `--check-prefix=VERIFY-STABS`, `--keep-icf-stabs`.
- Validation is FileCheck-driven in 4 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 289 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
