# Research: sources/llvm-project/lld/test/MachO/export-options.s
## Purpose
This file is a Mach-O lld lit test covering exported symbol option filtering. It acts as a negative diagnostic regression test across x86_64-apple-macos, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos`, `-o`, `--format=darwin`, `-dylib`, `-exported_symbol`, `-unexported_symbol`, `--check-prefix=CONFLICT`, `-exported_symbols_list`, `-no_exported_symbols`, `--check-prefix=CONFLICT-NO-EXPORTS`, `--check-prefix=UNDEF`, `-undefined`, ... .
- Mach-O sections named in the fixture include `__TEXT`, `__text`, `__DATA`.
- Symbols/data labels that shape assertions include `_keep_globl`, `_keep_lazy`, `_TEXT`, `_text`, `_private_extern`, `_hide_globl`, `_foo`, `_undef`, `_tlv`, `_private`, `_DATA`, `_thread_vars`, `_private_extern1`, `_private_extern2`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 108 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `default.s`, `lazydef.s`, `symdefs.s`, `literals.txt`, `globbys.txt`, `autohide.s`, `autohide-private-extern.s`, `glob-private-extern.s`, `weak-private-extern.s`, `too-many-warnings.s`.
- One or more commands are intentionally wrapped in `not`, so the expected control flow includes linker rejection and stderr matching.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- builds archive inputs with `llvm-ar`.

## Integration Points
- connects to dead-strip root marking, section liveness, and map output.
- connects to export trie construction and serialized load-command payloads.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `%no-fatal-warnings-lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `split-file`, `llvm-ar`, `not`, `echo`.
- Link actions: 28 linker invocations, including 9 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos`, `-o`, `--format=darwin`, `-dylib`, `-exported_symbol`, `-unexported_symbol`, `--check-prefix=CONFLICT`, `-exported_symbols_list`, `-no_exported_symbols`, `--check-prefix=CONFLICT-NO-EXPORTS`, `--check-prefix=UNDEF`, `-undefined`, `--macho`, `--syms`.
- Validation is FileCheck-driven in 28 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 343 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
