# Research: sources/llvm-project/lld/test/MachO/double-unwind-info.s
## Purpose
This file is a Mach-O lld lit test covering duplicate unwind info tolerance. It acts as a positive behavior regression test, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-dylib`, `-lSystem`, `-o`.
- Symbols/data labels that shape assertions include `_spacer`, `_foo`.

## Control Flow
- The lit script executes 2 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses neighboring Mach-O input fixtures referenced through `%S/Inputs`.
- uses YAML object descriptions converted by `yaml2obj`.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `yaml2obj`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-dylib`, `-lSystem`, `-o`.
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 26 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
