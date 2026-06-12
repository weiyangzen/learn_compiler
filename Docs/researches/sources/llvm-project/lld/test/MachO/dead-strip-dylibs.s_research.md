# Research: sources/llvm-project/lld/test/MachO/dead-strip-dylibs.s
## Purpose
This file is a Mach-O lld lit test covering dead-stripping of dylib loads and weak/library references. It acts as a positive behavior regression test across x86_64-apple-macos, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-triple=x86_64-apple-macos`, `-filetype=obj`, `-o`, `-dylib`, `-mark_dead_strippable_dylib`, `-sub_library`, `-lSystem`, `-L`, `--check-prefix=NOBAR`, `--check-prefix=BAR`, `-dead_strip_dylibs`, `--check-prefix=NOBARSTRIP`, `-reexport_library`, ... .
- Symbols/data labels that shape assertions include `_foo`, `_main`, `_bar`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 57 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `main.s`, `foo.s`, `bar.s`, `linkopt_bar.s`, `weak-foo.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dead-strip root marking, section liveness, and map output.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-otool`, `FileCheck`, `split-file`, `opt`.
- Link actions: 26 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-triple=x86_64-apple-macos`, `-filetype=obj`, `-o`, `-dylib`, `-mark_dead_strippable_dylib`, `-sub_library`, `-lSystem`, `-L`, `--check-prefix=NOBAR`, `--check-prefix=BAR`, `-dead_strip_dylibs`, `--check-prefix=NOBARSTRIP`, `-reexport_library`, `-l`, `--check-prefix=NOREEXPORT`.
- Validation is FileCheck-driven in 21 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 145 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
