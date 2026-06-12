# Research: sources/llvm-project/lld/test/MachO/invalid/cfstring.s
## Purpose
This file is a Mach-O lld lit test covering CFString literal folding rejection. It acts as a negative diagnostic regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-framework`, `--icf=all`.
- Mach-O sections named in the fixture include `__DATA`.
- Symbols/data labels that shape assertions include `_cfstring`, `_uh_oh`, `_DATA`, `_unnamed_cfstring_`, `_CFConstantStringClassReference`.

## Control Flow
- The lit script executes 3 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (1 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- exercises framework lookup or framework load commands.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to dylib output mode, install names, and dependent-library metadata.
- connects to framework search path resolution and implicit load handling.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `not`, `mkdir`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-framework`, `--icf=all`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 1 `CHECK`/prefixed assertion line(s).
- Source size is 19 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
