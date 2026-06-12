# Research: sources/llvm-project/lld/test/MachO/demangle.s
## Purpose
This file is a Mach-O lld lit test covering diagnostic symbol demangling. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `--check-prefix=UNDEF`, `-demangle`, `--check-prefix=DEMANGLE-UNDEF`, `-exported_symbol`, `--check-prefix=EXPORT`, `--check-prefix=DEMANGLE-EXPORT`.
- Symbols/data labels that shape assertions include `_ZTIN3foo3bar4MethE`, `_ZTSN3foo3bar4MethE`, `_Z1fv`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 8 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `undefined-symbol.s`, `export-symbols.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `split-file`, `not`.
- Link actions: 4 linker invocations, including 4 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `--check-prefix=UNDEF`, `-demangle`, `--check-prefix=DEMANGLE-UNDEF`, `-exported_symbol`, `--check-prefix=EXPORT`, `--check-prefix=DEMANGLE-EXPORT`.
- Validation is FileCheck-driven in 4 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 46 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
