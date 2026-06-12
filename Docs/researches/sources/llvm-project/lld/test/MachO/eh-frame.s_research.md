# Research: sources/llvm-project/lld/test/MachO/eh-frame.s
## Purpose
This file is a Mach-O lld lit test covering eh_frame, compact unwind, and personality integration. It acts as a positive behavior regression test across x86_64-apple-macos10.15, arm64-apple-macos11.0, arm64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-macos10`, `-o`, `-lSystem`, `-lc`, `--macho`, `--syms`, `--indirect-symbols`, `--unwind-info`, `--dwarf=frames`, `-D`, `-m`, ... .
- Mach-O sections named in the fixture include `__eh_frame`, `__TEXT`, `__DATA_CONST`, `__text`, `__unwind_info`.
- Symbols/data labels that shape assertions include `_eh_frame`, `_TEXT`, `_DATA_CONST`, `_got`, `_gxx_personality_v0`, `_text`, `_f`, `_no_unwind`, `_g`, `_h`, `_gcc_except_tab`, `_my_personality`, `_unwind_info`, `_main`.

## Control Flow
- The lit script executes 21 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.
- `FileCheck` assertions (60 check line(s)) pin the observable contract; prefixes include `ALIGN`.

## Dependencies
- uses neighboring Mach-O input fixtures referenced through `%S/Inputs`.
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to EH frame parsing, CFI relocation handling, and compact-unwind emission.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-readobj`, `FileCheck`, `mkdir`.
- Link actions: 4 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-rf`, `-emit-compact-unwind-non-canonical=true`, `-filetype=obj`, `-triple=x86_64-apple-macos10`, `-o`, `-lSystem`, `-lc`, `--macho`, `--syms`, `--indirect-symbols`, `--unwind-info`, `--dwarf=frames`, `-D`, `-m`, `--check-prefix`, `--section-headers`.
- Validation is FileCheck-driven in 10 pipeline step(s).
- Expected output is encoded in 60 `CHECK`/prefixed assertion line(s).
- Source size is 172 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
