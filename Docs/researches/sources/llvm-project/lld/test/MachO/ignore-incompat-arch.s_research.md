# Research: sources/llvm-project/lld/test/MachO/ignore-incompat-arch.s
## Purpose
This file is a Mach-O lld lit test covering ignoring incompatible architecture slices. It acts as a positive behavior regression test across arm64-apple-macos, x86_64-apple-macos, x86_64, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=arm64-apple-macos`, `-o`, `-triple=x86_64-apple-macos`, `-map`, `-arch`, `-check-prefix=X86-WARNING`, `-check-prefix=ARM64-WARNING`, `--check-prefix=SYM-X86`, `--input-file=`, `--check-prefix=SYM-ARM64`.
- Symbols/data labels that shape assertions include `_callee`, `_caller`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 23 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `callee.s`, `caller.s`, `main.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- builds archive inputs with `llvm-ar`.

## Integration Points
- Integrates with the Mach-O driver, input-file parser, symbol table, writer layout, and LLVM lit/FileCheck regression harness.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%no-fatal-warnings-lld`, `llvm-mc`, `FileCheck`, `split-file`, `llvm-ar`.
- Link actions: 4 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=arm64-apple-macos`, `-o`, `-triple=x86_64-apple-macos`, `-map`, `-arch`, `-check-prefix=X86-WARNING`, `-check-prefix=ARM64-WARNING`, `--check-prefix=SYM-X86`, `--input-file=`, `--check-prefix=SYM-ARM64`.
- Validation is FileCheck-driven in 8 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 72 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
