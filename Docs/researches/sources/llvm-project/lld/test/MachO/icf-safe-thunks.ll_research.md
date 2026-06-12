# Research: sources/llvm-project/lld/test/MachO/icf-safe-thunks.ll
## Purpose
This file is a Mach-O lld lit test covering safe-thunks ICF on arm64. It acts as a positive behavior regression test across arm64-apple-macos, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-O3`, `-o`, `-enable-machine-outliner=never`, `-mtriple`, `-addrsig`, `-arch`, `-lSystem`, `--icf=safe_thunks`, `-dylib`, `-map`, `-d`, `--macho`, ... .
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_TEXT`, `_text`, `_func_unique_1`, `_func_unique_2_canmerge`, `_func_2identical_v1`, `_func_3identical_v1`, `_func_3identical_v1_canmerge`, `_func_3identical_v2_canmerge`, `_func_3identical_v3_canmerge`, `_func_call_thunked_1_nomerge`, `_func_call_thunked_2_nomerge`, `_func_call_thunked_2_merge`, `_call_all_funcs`, `_take_func_addr`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 5 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `a.cpp`, `gen`, `a.ll`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (44 check line(s)) pin the observable contract; prefixes include `CHECK-ARM64`, `CHECK-ARM64-MAP`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- lowers LLVM IR to target object code with `llc`.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-objdump`, `FileCheck`, `split-file`, `llc`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-O3`, `-o`, `-enable-machine-outliner=never`, `-mtriple`, `-addrsig`, `-arch`, `-lSystem`, `--icf=safe_thunks`, `-dylib`, `-map`, `-d`, `--macho`, `--check-prefixes=CHECK-ARM64`, `--check-prefixes=CHECK-ARM64-MAP`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- Expected output is encoded in 44 `CHECK`/prefixed assertion line(s).
- Source size is 260 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
