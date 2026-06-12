# Research: sources/llvm-project/lld/test/MachO/data-in-code-section-ordering.s
## Purpose
This file is a Mach-O lld lit test covering Mach-O data-in-code entry generation and ordering. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-e`, `-filetype=obj`, `--triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-lSystem`, `-order_file`, `--macho`, `--syms`, `--data-in-code`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_first`, `_second`, `_third`, `_TEXT`, `_text`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 11 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `order.txt`, `input.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (9 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `sed`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-e`, `-filetype=obj`, `--triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-lSystem`, `-order_file`, `--macho`, `--syms`, `--data-in-code`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 9 `CHECK`/prefixed assertion line(s).
- Source size is 39 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
