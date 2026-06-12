# Research: sources/llvm-project/lld/test/MachO/icf-only-lsda-folded.s
## Purpose
This file is a Mach-O lld lit test covering ICF with LSDA-only unwind differences. It acts as a positive behavior regression test across x86_64-apple-darwin19.0.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-dylib`, `-dead_strip`, `--icf=all`, `--macho`, `--syms`, `--unwind-info`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`, `__unwind_info`.
- Symbols/data labels that shape assertions include `_TEXT`, `_gcc_except_tab`, `_exception0`, `_exception1`, `_text`, `_foo`, `_bar`, `_unwind_info`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 4 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `test.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (13 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to dead-strip root marking, section liveness, and map output.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-dylib`, `-dead_strip`, `--icf=all`, `--macho`, `--syms`, `--unwind-info`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 13 `CHECK`/prefixed assertion line(s).
- Source size is 65 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
