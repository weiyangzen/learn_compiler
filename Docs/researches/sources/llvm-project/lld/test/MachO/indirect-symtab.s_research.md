# Research: sources/llvm-project/lld/test/MachO/indirect-symtab.s
## Purpose
This file is a Mach-O lld lit test covering indirect symbol table construction. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-lSystem`, `--macho`, `-d`, `--no-show-raw-insn`, `--indirect-symbols`, `-l`, `--check-prefix=DYSYMTAB`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`, `__DATA_CONST`, `__DATA`.
- Symbols/data labels that shape assertions include `_TEXT`, `_text`, `_main`, `_foo`, `_bar`, `_baz`, `_foo_tlv`, `_bar_tlv`, `_foo_fn`, `_bar_fn`, `_stubs`, `_DATA_CONST`, `_got`, `_stub_binder`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 8 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `libfoo.s`, `test.s`, `bar.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (29 check line(s)) pin the observable contract; prefixes include `DYSYMTAB`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `FileCheck`, `split-file`.
- Link actions: 2 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-lSystem`, `--macho`, `-d`, `--no-show-raw-insn`, `--indirect-symbols`, `-l`, `--check-prefix=DYSYMTAB`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- Expected output is encoded in 29 `CHECK`/prefixed assertion line(s).
- Source size is 78 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
