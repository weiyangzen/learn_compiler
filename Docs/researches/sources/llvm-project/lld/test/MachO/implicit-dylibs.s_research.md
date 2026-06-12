# Research: sources/llvm-project/lld/test/MachO/implicit-dylibs.s
## Purpose
This file is a Mach-O lld lit test covering dylib ID, load, and re-export metadata. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-lSystem`, `-install_name`, `-sf`, `-F`, `-framework`, `-sub_umbrella`, `-syslibroot`, `-lc`, ... .
- Mach-O sections named in the fixture include `__DATA`.
- Symbols/data labels that shape assertions include `_DATA`, `_data`, `_foo`, `_toplevel`, `_sublevel`, `_framework_foo`, `_framework_bar`, `_framework_baz`, `_gxx_personality_v0`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 44 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `libfoo.s`, `libtoplevel.s`, `libsublevel.s`, `framework-foo.s`, `framework-bar.s`, `framework-baz.s`, `test.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (8 check line(s)) pin the observable contract; prefixes include `LOAD`, `NO-IMPLICIT`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.
- exercises framework lookup or framework load commands.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.
- connects to framework search path resolution and implicit load handling.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `FileCheck`, `split-file`, `not`, `sed`, `echo`, `mkdir`.
- Link actions: 11 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-lSystem`, `-install_name`, `-sf`, `-F`, `-framework`, `-sub_umbrella`, `-syslibroot`, `-lc`, `-ltoplevel`, `-lunused`.
- Validation is FileCheck-driven in 4 pipeline step(s).
- Expected output is encoded in 8 `CHECK`/prefixed assertion line(s).
- Source size is 139 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
