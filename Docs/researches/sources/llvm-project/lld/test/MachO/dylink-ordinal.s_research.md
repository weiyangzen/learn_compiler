# Research: sources/llvm-project/lld/test/MachO/dylink-ordinal.s
## Purpose
This file is a Mach-O lld lit test covering dylib ordinal assignment in bind opcodes. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `--no-leading-lines`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-L`, `-lFoo`, `-lBar`, `-lSystem`, `--lazy-bind`, `-d`, `--no-show-raw-insn`, `-m`, `--check-prefix=NM`, ... .
- Mach-O sections named in the fixture include `__DATA`, `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_DATA`, `_la_symbol_ptr`, `_foo`, `_bar`, `_TEXT`, `_text`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 6 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `libFoo.tbd`, `!tapi-tbd`, `libBar.tbd`, `main.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (7 check line(s)) pin the observable contract; prefixes include `NM`, `LOAD`.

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
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `FileCheck`, `split-file`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `--no-leading-lines`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-L`, `-lFoo`, `-lBar`, `-lSystem`, `--lazy-bind`, `-d`, `--no-show-raw-insn`, `-m`, `--check-prefix=NM`, `--check-prefix=LOAD`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- Expected output is encoded in 7 `CHECK`/prefixed assertion line(s).
- Source size is 67 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
