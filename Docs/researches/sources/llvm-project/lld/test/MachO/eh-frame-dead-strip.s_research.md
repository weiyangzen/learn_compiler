# Research: sources/llvm-project/lld/test/MachO/eh-frame-dead-strip.s
## Purpose
This file is a Mach-O lld lit test covering Mach-O dead-strip graph roots, references, and map output. It acts as a positive behavior regression test across x86_64-apple-macos11.0, arm64-apple-macos11.0, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos11`, `-o`, `-dylib`, `-dead_strip`, `--eh-frame`, `--check-prefixes`, `-triple=arm64-apple-macos11`, `-arch`.
- Symbols/data labels that shape assertions include `_fun`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 13 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `strong.s`, `weak.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (7 check line(s)) pin the observable contract; prefixes include `CHECK`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to dead-strip root marking, section liveness, and map output.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `FileCheck`, `split-file`.
- Link actions: 4 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos11`, `-o`, `-dylib`, `-dead_strip`, `--eh-frame`, `--check-prefixes`, `-triple=arm64-apple-macos11`, `-arch`.
- Validation is FileCheck-driven in 4 pipeline step(s).
- Expected output is encoded in 7 `CHECK`/prefixed assertion line(s).
- Source size is 46 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
