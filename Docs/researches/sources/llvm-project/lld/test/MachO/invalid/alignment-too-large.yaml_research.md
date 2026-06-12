# Research: sources/llvm-project/lld/test/MachO/invalid/alignment-too-large.yaml
## Purpose
This file is a Mach-O lld lit test covering invalid oversized section alignment diagnostics. It acts as a negative diagnostic regression test, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-o`.
- Mach-O sections named in the fixture include `__text`, `__TEXT`.
- Symbols/data labels that shape assertions include `_text`, `_TEXT`, `_main`.
- YAML object keys exercised include `FileHeader`, `magic`, `cputype`, `cpusubtype`, `filetype`, `ncmds`, `sizeofcmds`, `flags`, `reserved`, `LoadCommands`, `cmdsize`, `segname`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 2 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `!mach-o`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (1 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses YAML object descriptions converted by `yaml2obj`.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `FileCheck`, `yaml2obj`, `not`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-o`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 1 `CHECK`/prefixed assertion line(s).
- Source size is 58 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
