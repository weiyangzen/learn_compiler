# Research: sources/llvm-project/lld/test/MachO/icf-literals.s
## Purpose
This file is a Mach-O lld lit test covering ICF interactions with literal sections. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `--icf=all`, `--macho`, `--syms`, `-d`.
- Mach-O sections named in the fixture include `__TEXT`, `__cstring`, `__text`.
- Symbols/data labels that shape assertions include `_main`, `_foo2_ref`, `_foo2_neg_offset_ref`, `_foo2_pos_offset_ref`, `_bar2_ref`, `_baz2_ref`, `_qux2_ref`, `_sub_str_a_b`, `_sub_str_b_a`, `_sub_lit_a_b`, `_sub_lit_b_a`, `_TEXT`, `_cstring`, `_foo1`, ... .

## Control Flow
- The lit script executes 4 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (37 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to CStringSection merging, deduplication, tail-merging, and alignment code.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `mkdir`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `--icf=all`, `--macho`, `--syms`, `-d`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 37 `CHECK`/prefixed assertion line(s).
- Source size is 139 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
