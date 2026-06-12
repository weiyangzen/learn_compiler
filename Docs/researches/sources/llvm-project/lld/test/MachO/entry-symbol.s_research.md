# Research: sources/llvm-project/lld/test/MachO/entry-symbol.s
## Purpose
This file is a Mach-O lld lit test covering entry symbol selection. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-dylib`, `-e`, `--macho`, `--all-headers`, `--syms`, `--indirect-symbols`, `--lazy-bind`, `--check-prefix=DYSYM`, `-DDYLIB=libfoo`, ... .
- Mach-O sections named in the fixture include `__TEXT`, `__text`, `__DATA`.
- Symbols/data labels that shape assertions include `_not_main`, `_TEXT`, `_text`, `_text.`, `_dysym_main`, `_stubs`, `_DATA`, `_la_symbol_ptr`, `_weak_dysym_main`, `_missing`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 16 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `libfoo.s`, `not-main.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (10 check line(s)) pin the observable contract; prefixes include `DYSYM`, `WEAK-DYSYM`, `DYLIB-NO-MAIN`, `UNDEFINED`, `DEFAULT-ENTRY`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `not`.
- Link actions: 8 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-dylib`, `-e`, `--macho`, `--all-headers`, `--syms`, `--indirect-symbols`, `--lazy-bind`, `--check-prefix=DYSYM`, `-DDYLIB=libfoo`, `-undefined`, `-DDYLIB=flat-namespace`.
- Validation is FileCheck-driven in 7 pipeline step(s).
- Expected output is encoded in 10 `CHECK`/prefixed assertion line(s).
- Source size is 79 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
