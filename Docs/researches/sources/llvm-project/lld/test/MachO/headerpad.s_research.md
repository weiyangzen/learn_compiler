# Research: sources/llvm-project/lld/test/MachO/headerpad.s
## Purpose
This file is a Mach-O lld lit test covering Mach-O header padding options. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `--macho`, `--all-headers`, `--check-prefix=PADx`, `-headerpad`, `--check-prefix=PAD0`, `-headerpad_max_install_names`, `--check-prefix=PAD11`, `-dylib`, `--check-prefix=PADMAX`, ... .
- Mach-O sections named in the fixture include `__text`, `__TEXT`.
- Symbols/data labels that shape assertions include `_text`, `_TEXT`, `_main`.

## Control Flow
- The lit script executes 29 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `echo`, `mkdir`.
- Link actions: 5 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `--macho`, `--all-headers`, `--check-prefix=PADx`, `-headerpad`, `--check-prefix=PAD0`, `-headerpad_max_install_names`, `--check-prefix=PAD11`, `-dylib`, `--check-prefix=PADMAX`, `-lSystem`, `-sub_library`.
- Validation is FileCheck-driven in 10 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 93 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
