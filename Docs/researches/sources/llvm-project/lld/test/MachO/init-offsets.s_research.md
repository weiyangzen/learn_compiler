# Research: sources/llvm-project/lld/test/MachO/init-offsets.s
## Purpose
This file is a Mach-O lld lit test covering init-offset metadata emission. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-init_offsets`, `-undefined`, `-lv`, `--check-prefix=FLAGS`, `--implicit-check-not=__mod_init_func`, `-l`, `--macho`, `--print-imm-hex`, `--section=__TEXT`, ... .
- Mach-O sections named in the fixture include `__TEXT`, `__text`, `__DATA`.
- Symbols/data labels that shape assertions include `_mod_init_func`, `_TEXT`, `_stubs`, `_init_offsets`, `_init_ptr`, `_init_offsets.`, `_mod_init_func.`, `_isnan`, `_undefined`, `_text`, `_first_init`, `_second_init`, `_main`, `_init_ptr_1`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 12 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `first.s`, `second.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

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
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `FileCheck`, `split-file`, `not`, `echo`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-init_offsets`, `-undefined`, `-lv`, `--check-prefix=FLAGS`, `--implicit-check-not=__mod_init_func`, `-l`, `--macho`, `--print-imm-hex`, `--section=__TEXT`, `--syms`, `--dump-section=__TEXT`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 77 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
