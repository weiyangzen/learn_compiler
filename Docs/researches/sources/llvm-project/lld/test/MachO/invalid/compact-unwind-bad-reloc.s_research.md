# Research: sources/llvm-project/lld/test/MachO/invalid/compact-unwind-bad-reloc.s
## Purpose
This file is a Mach-O lld lit test covering bad compact-unwind relocation diagnostics. It acts as a negative diagnostic regression test across x86_64-apple-darwin19.0.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-lSystem`, `-dylib`, `-lc`.
- Mach-O sections named in the fixture include `__TEXT`.
- Symbols/data labels that shape assertions include `_compact_unwind`, `_data`, `_TEXT`, `_not_a_function`, `_gxx_personality_v0`, `_not_a_function_2`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 3 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `bad-function.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (2 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to compact-unwind input validation and personality table generation.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `split-file`, `not`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-o`, `-lSystem`, `-dylib`, `-lc`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 2 `CHECK`/prefixed assertion line(s).
- Source size is 24 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
