# Research: sources/llvm-project/lld/test/MachO/cstring.ll
## Purpose
This file is a Mach-O lld lit test covering cstring literal section splitting. It acts as a positive behavior regression test, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-o`, `-dylib`, `--separate-cstring-literal-sections`, `--macho`, `--section-headers`, `--no-separate-cstring-literal-sections`, `--check-prefix=CSTR`.
- Mach-O sections named in the fixture include `__cstring`, `__objc_classname`, `__objc_methname`, `__objc_methtype`, `__TEXT`.
- Symbols/data labels that shape assertions include `_cstring`, `_new_sec`, `_objc_classname`, `_objc_methname`, `_objc_methtype`, `_TEXT`.

## Control Flow
- The lit script executes 4 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (5 check line(s)) pin the observable contract; prefixes include `CSTR`.

## Dependencies
- assembles LLVM IR bitcode with `llvm-as`.

## Integration Points
- connects to CStringSection merging, deduplication, tail-merging, and alignment code.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-objdump`, `FileCheck`, `llvm-as`.
- Link actions: 3 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-o`, `-dylib`, `--separate-cstring-literal-sections`, `--macho`, `--section-headers`, `--no-separate-cstring-literal-sections`, `--check-prefix=CSTR`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- Expected output is encoded in 5 `CHECK`/prefixed assertion line(s).
- Source size is 32 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
