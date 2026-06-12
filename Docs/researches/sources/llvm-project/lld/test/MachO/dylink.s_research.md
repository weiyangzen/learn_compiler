# Research: sources/llvm-project/lld/test/MachO/dylink.s
## Purpose
This file is a Mach-O lld lit test covering dynamic library discovery and linkage. It acts as a positive behavior regression test across x86_64-apple-darwin, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-install_name`, `-compatibility_version`, `-current_version`, `--check-prefix=NOSYM`, `-L`, `-lhello`, `-lgoodbye`, `--no-print-imm-hex`, `--bind`, ... .
- Mach-O sections named in the fixture include `__DATA_CONST`, `__DATA`, `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_DATA_CONST`, `_got`, `_hello_world`, `_hello_its_me`, `_goodbye_world`, `_DATA`, `_data`, `_TEXT`, `_text`, `_main`.

## Control Flow
- The lit script executes 23 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (13 check line(s)) pin the observable contract; prefixes include `NOSYM`, `NM`, `LOAD`.

## Dependencies
- uses neighboring Mach-O input fixtures referenced through `%p/Inputs`.

## Integration Points
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`, `mkdir`.
- Link actions: 4 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-p`, `-filetype=obj`, `-triple=x86_64-apple-darwin`, `-o`, `-dylib`, `-install_name`, `-compatibility_version`, `-current_version`, `--check-prefix=NOSYM`, `-L`, `-lhello`, `-lgoodbye`, `--no-print-imm-hex`, `--bind`, `-d`, `--no-show-raw-insn`.
- Validation is FileCheck-driven in 6 pipeline step(s).
- Expected output is encoded in 13 `CHECK`/prefixed assertion line(s).
- Source size is 96 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
