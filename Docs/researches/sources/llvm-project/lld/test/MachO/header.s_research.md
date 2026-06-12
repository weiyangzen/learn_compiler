# Research: sources/llvm-project/lld/test/MachO/header.s
## Purpose
This file is a Mach-O lld lit test covering Mach-O header CPU/filetype flags. It acts as a positive behavior regression test across x86_64-apple-darwin, arm64-apple-darwin, arm64_32-apple-watchos, x86_64, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-triple=arm64-apple-darwin`, `-triple=arm64_32-apple-watchos`, `-lSystem`, `-arch`, `-dylib`, `--macho`, `--private-header`, `--check-prefix=EXEC`, `-DCPU=X86_64`, ... .
- Symbols/data labels that shape assertions include `_main`.

## Control Flow
- The lit script executes 13 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `mkdir`.
- Link actions: 4 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-triple=arm64-apple-darwin`, `-triple=arm64_32-apple-watchos`, `-lSystem`, `-arch`, `-dylib`, `--macho`, `--private-header`, `--check-prefix=EXEC`, `-DCPU=X86_64`, `-DSUBTYPE=ALL`, `-DCAPS=LIB64`.
- Validation is FileCheck-driven in 4 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 28 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
