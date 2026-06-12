# Research: sources/llvm-project/lld/test/MachO/flat-namespace-dysyms.s
## Purpose
This file is a Mach-O lld lit test covering flat namespace dynamic symbol table output. It acts as a negative diagnostic regression test across x86_64-apple-macos, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos`, `-o`, `-dylib`, `-lSystem`, `-flat_namespace`, `-t`, `--reproduce`, `--check-prefix=T`, `--macho`, `--all-headers`, `--check-prefix=HEADERBITS`, `--bind`, ... .
- Mach-O sections named in the fixture include `__DATA_CONST`, `__DATA`.
- Symbols/data labels that shape assertions include `_DATA_CONST`, `_got`, `_DATA`, `_la_symbol_ptr`, `_bar`, `_baz`, `_foo`, `_quux`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 25 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `foo.s`, `bar.s`, `baz.s`, `main.s`, `main-with-undef.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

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
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-readobj`, `FileCheck`, `split-file`, `not`, `cd`.
- Link actions: 5 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos`, `-o`, `-dylib`, `-lSystem`, `-flat_namespace`, `-t`, `--reproduce`, `--check-prefix=T`, `--macho`, `--all-headers`, `--check-prefix=HEADERBITS`, `--bind`, `--lazy-bind`, `--weak-bind`.
- Validation is FileCheck-driven in 8 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 107 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
