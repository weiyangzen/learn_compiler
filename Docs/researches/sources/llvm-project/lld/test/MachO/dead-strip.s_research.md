# Research: sources/llvm-project/lld/test/MachO/dead-strip.s
## Purpose
This file is a Mach-O lld lit test covering Mach-O dead-strip graph roots, references, and map output. It acts as a positive behavior regression test across x86_64-apple-macos, x86_64-apple-darwin19.0.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos`, `-o`, `-lSystem`, `-dead_strip`, `-map`, `-u`, `--syms`, `--section-headers`, `--check-prefix=EXEC`, `--implicit-check-not`, `--macho`, `--section=__DATA`, ... .
- Mach-O sections named in the fixture include `__DATA`, `__text`, `__TEXT`, `__unwind_info`, `__cstring`, `__eh_frame`.
- Symbols/data labels that shape assertions include `_ref_private_extern_u`, `_unref`, `_DATA`, `_ref_section`, `_PAGEZERO`, `_text`, `_got`, `_common`, `_ref_data`, `_ref_local`, `_ref_from_no_dead_strip_globl`, `_no_dead_strip_local`, `_ref_from_no_dead_strip_local`, `_main`, ... .
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 118 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `duplicate1.s`, `duplicate2.s`, `basics.s`, `exported-symbol.s`, `abs.s`, `mod-funcs.s`, `dylib.s`, `strip-dylib-ref.s`, `live-support.s`, `live-support-iterations.s`, ... .
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.
- uses `dsymutil` to verify debug information after linking.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to dead-strip root marking, section liveness, and map output.
- connects to CStringSection merging, deduplication, tail-merging, and alignment code.
- connects to EH frame parsing, CFI relocation handling, and compact-unwind emission.
- connects to compact-unwind input validation and personality table generation.
- connects to export trie construction and serialized load-command payloads.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Diagnostic wording and failure ordering are part of the contract; unrelated parser changes can break the FileCheck match even when rejection still happens.
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `FileCheck`, `split-file`, `not`, `dsymutil`.
- Link actions: 22 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-macos`, `-o`, `-lSystem`, `-dead_strip`, `-map`, `-u`, `--syms`, `--section-headers`, `--check-prefix=EXEC`, `--implicit-check-not`, `--macho`, `--section=__DATA`, `--exports-trie`, `--indirect-symbols`.
- Validation is FileCheck-driven in 24 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 1014 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
