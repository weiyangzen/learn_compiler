# Research: sources/llvm-project/lld/test/MachO/framework.s
## Purpose
This file is a Mach-O lld lit test covering framework path lookup and linking. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-p`, `-dylib`, `-install_name`, `-sf`, `-lSystem`, `-F`, `-framework`, `--macho`, `--lazy-bind`, `--check-prefix=NOSUFFIX`, ... .
- Mach-O sections named in the fixture include `__DATA`.
- Symbols/data labels that shape assertions include `_DATA`, `_la_symbol_ptr`, `_foo`, `_main`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 14 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `foo.s`, `test.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.
- exercises framework lookup or framework load commands.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.
- connects to framework search path resolution and implicit load handling.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `mkdir`.
- Link actions: 5 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-p`, `-dylib`, `-install_name`, `-sf`, `-lSystem`, `-F`, `-framework`, `--macho`, `--lazy-bind`, `--check-prefix=NOSUFFIX`, `--check-prefix=SUFFIX`.
- Validation is FileCheck-driven in 3 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 36 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
