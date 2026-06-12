# Research: sources/llvm-project/lld/test/MachO/cstring-dedup.s
## Purpose
This file is a Mach-O lld lit test covering cstring literal deduplication. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `--macho`, `--section=`, `--check-prefix=STR`, `--implicit-check-not`, `--syms`, `--section-headers`, `--check-prefix=HEADER`.
- Mach-O sections named in the fixture include `__TEXT`, `__cstring`, `__DATA`.
- Symbols/data labels that shape assertions include `_TEXT`, `_cstring`, `_DATA`, `_cstring.`, `_local_foo1`, `_local_foo2`, `_globl_foo1`, `_globl_foo2`, `_bar1`, `_bar2`, `_zero1`, `_zero2`, `_baz1`, `_baz2`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 8 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `test.s`, `more-foo.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (22 check line(s)) pin the observable contract; prefixes include `STR`, `HEADER`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to CStringSection merging, deduplication, tail-merging, and alignment code.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-readobj`, `FileCheck`, `split-file`, `not`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `--macho`, `--section=`, `--check-prefix=STR`, `--implicit-check-not`, `--syms`, `--section-headers`, `--check-prefix=HEADER`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- Expected output is encoded in 22 `CHECK`/prefixed assertion line(s).
- Source size is 106 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
