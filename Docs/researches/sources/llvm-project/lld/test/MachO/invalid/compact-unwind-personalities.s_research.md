# Research: sources/llvm-project/lld/test/MachO/invalid/compact-unwind-personalities.s
## Purpose
This file is a Mach-O lld lit test covering compact-unwind personality diagnostics. It acts as a negative diagnostic regression test across x86_64-apple-darwin19.0.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-lSystem`, `-lc`, `--check-prefix=TOO-MANY`, `--check-prefix=UNDEF`, `-emit-compact-unwind-non-canonical=false`, `--macho`, `--indirect-symbols`, `--dwarf=frames`, `--check-prefix=DWARF`, `-D`.
- Symbols/data labels that shape assertions include `_gxx_personality_v0`, `_main`, `_personality_1`, `_personality_2`, `_personality_3`, `_foo`, `_bar`, `_baz`.

## Control Flow
- The lit script executes 6 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`.
- Link actions: 3 linker invocations, including 2 expected-failure path(s).
- Key options visible in RUN lines include `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-lSystem`, `-lc`, `--check-prefix=TOO-MANY`, `--check-prefix=UNDEF`, `-emit-compact-unwind-non-canonical=false`, `--macho`, `--indirect-symbols`, `--dwarf=frames`, `--check-prefix=DWARF`, `-D`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 64 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
