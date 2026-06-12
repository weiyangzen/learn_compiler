# Research: sources/llvm-project/lld/test/MachO/eh-frame-personality-dedup.s
## Purpose
This file is a Mach-O lld lit test covering personality function deduplication in unwind metadata. It acts as a positive behavior regression test across x86_64-apple-darwin19.0.0, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-emit-compact-unwind-non-canonical=true`, `-o`, `-dylib`, `--relocations`, `--check-prefix=SECT-RELOC`, `--macho`, `--unwind-info`.
- Mach-O sections named in the fixture include `__text`.
- Symbols/data labels that shape assertions include `_compact_unwind`, `_text`, `_fun`, `_my_personality`.
- The file also defines embedded test inputs with `split-file` member names, which are part of the test data contract.

## Control Flow
- The lit script executes 6 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- Embedded split-file members drive the scenario: `eh-frame.s`, `cu.s`.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (1 check line(s)) pin the observable contract; prefixes include `SECT-RELOC`.

## Dependencies
- uses `split-file` to materialize multiple embedded input members.

## Integration Points
- connects to compact-unwind input validation and personality table generation.
- connects to dylib output mode, install names, and dependent-library metadata.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-readobj`, `FileCheck`, `split-file`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-filetype=obj`, `-triple=x86_64-apple-darwin19`, `-emit-compact-unwind-non-canonical=true`, `-o`, `-dylib`, `--relocations`, `--check-prefix=SECT-RELOC`, `--macho`, `--unwind-info`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- Expected output is encoded in 1 `CHECK`/prefixed assertion line(s).
- Source size is 43 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
