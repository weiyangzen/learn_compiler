# Research: sources/llvm-project/lld/test/MachO/dead-strip-align.s
## Purpose
This file is a Mach-O lld lit test covering dead-strip layout alignment preservation. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-dead_strip`, `-l`, `--check-prefix=SECT`, `-vs`.
- Mach-O sections named in the fixture include `__TEXT`, `__cstring`.
- Symbols/data labels that shape assertions include `_TEXT`, `_cstring`, `_foo`, `_hi`, `_main`.

## Control Flow
- The lit script executes 4 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (2 check line(s)) pin the observable contract; prefixes include `SECT`.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dead-strip root marking, section liveness, and map output.
- connects to CStringSection merging, deduplication, tail-merging, and alignment code.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-otool`, `FileCheck`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-lSystem`, `-dead_strip`, `-l`, `--check-prefix=SECT`, `-vs`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- Expected output is encoded in 2 `CHECK`/prefixed assertion line(s).
- Source size is 46 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
