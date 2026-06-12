# Research: sources/llvm-project/lld/test/MachO/invalid/invalid-relocation-pcrel.yaml
## Purpose
This file is a Mach-O lld lit test covering invalid relocation pcrel diagnostics. It acts as a negative diagnostic regression test, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-o`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_TEXT`, `_text`, `_foo`, `_main`.
- YAML object keys exercised include `FileHeader`, `magic`, `cputype`, `cpusubtype`, `filetype`, `ncmds`, `sizeofcmds`, `flags`, `reserved`, `LoadCommands`, `cmdsize`, `segname`.

## Control Flow
- The lit script executes 4 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.
- `FileCheck` assertions (1 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses YAML object descriptions converted by `yaml2obj`.
- builds archive inputs with `llvm-ar`.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `FileCheck`, `yaml2obj`, `llvm-ar`, `not`, `mkdir`.
- Link actions: 1 linker invocations, including 1 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-o`.
- Validation is FileCheck-driven in 1 pipeline step(s).
- Expected output is encoded in 1 `CHECK`/prefixed assertion line(s).
- Source size is 101 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
