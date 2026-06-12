# Research: sources/llvm-project/lld/test/MachO/cstring-tailmerge-objc.s
## Purpose
This file is a Mach-O lld lit test covering Objective-C method-name cstring tail merging. It acts as a positive behavior regression test across arm64-apple-darwin, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-dylib`, `-arch`, `--tail-merge-strings`, `--macho`, `--section=`, `--implicit-check-not=error`, `--no-tail-merge-strings`, `--check-prefixes=CHECK`.
- Mach-O sections named in the fixture include `__TEXT`, `__objc_methname`, `__text`, `__objc_empty_vtable`, `__DATA`, `__objc_data`, `__objc_empty_cache`, `__OBJC_CLASS_RO_`, `__OBJC_METACLASS_RO_`, `__objc_classname`, `__objc_const`, `__objc_methtype`, ... .
- Symbols/data labels that shape assertions include `_TEXT`, `_objc_methname`, `_attribute__`, `_objc_empty_cache`, `_objc_empty_vtable`, `_text`, `_DATA`, `_common`, `_objc_data`, `_OBJC_CLASS_$_Foo`, `_Foo`, `_OBJC_METACLASS_$_Foo`, `_OBJC_CLASS_RO_$_Foo`, `_OBJC_METACLASS_RO_$_Foo`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 6 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `a.mm`, `gen`, `a.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (2 check line(s)) pin the observable contract; prefixes include `CHECK`, `NOMERGE`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `not`.
- Link actions: 2 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=arm64-apple-darwin`, `-o`, `-dylib`, `-arch`, `--tail-merge-strings`, `--macho`, `--section=`, `--implicit-check-not=error`, `--no-tail-merge-strings`, `--check-prefixes=CHECK`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- Expected output is encoded in 2 `CHECK`/prefixed assertion line(s).
- Source size is 144 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
