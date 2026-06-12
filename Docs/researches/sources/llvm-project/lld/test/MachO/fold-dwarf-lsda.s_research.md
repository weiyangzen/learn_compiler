# Research: sources/llvm-project/lld/test/MachO/fold-dwarf-lsda.s
## Purpose
This file is a Mach-O lld lit test covering ICF folding with DWARF LSDA references. It acts as a positive behavior regression test across x86_64-apple-macos9, x86_64, using only local assembly, LLVM IR, or YAML fixtures embedded in the test file and its RUN script.

## Important APIs/Data Structures
- Command-line surface under test: `-filetype=obj`, `-triple=x86_64-apple-macos9`, `-o`, `--macho`, `--unwind-info`, `--dwarf=frames`, `--check-prefix=PRE`, `-lSystem`, `-lc`, `--icf=all`, `-arch`, `-platform_version`, `--syms`, `--check-prefix=POST`.
- Mach-O sections named in the fixture include `__TEXT`, `__text`.
- Symbols/data labels that shape assertions include `_compact_unwind`, `_TEXT`, `_gcc_except_tab`, `_text`, `_f0`, `_f1`, `_g`, `_main`.

## Control Flow
- The lit script executes 4 RUN command line(s), starting from object or bitcode construction and ending in link-time inspection or expected diagnostics.
- The successful path links an output and checks Mach-O metadata, symbol layout, section bytes, or debug/unwind records.

## Dependencies
- depends on the standard `-lSystem` test-library linkage convention.

## Integration Points
- connects to lld Mach-O identical code folding and its map/debug/unwind consequences.
- connects to compact-unwind input validation and personality table generation.

## Risks
- Section names, alignment, and offsets are tightly specified, so layout changes in the writer can create observable churn.
- Symbol spelling and demangling are checked through tool output; symbol-table ordering or visibility changes can affect this test.
- Architecture-specific relocation, stub, or header behavior is involved; changing target defaults may require updating expected output.
- The test relies on external LLVM inspection tools producing stable textual output.

## Test/Build Signals
- Toolchain exercised: `%lld`, `llvm-mc`, `llvm-objdump`, `FileCheck`.
- Link actions: 1 linker invocations, including 0 expected-failure path(s).
- Key options visible in RUN lines include `-filetype=obj`, `-triple=x86_64-apple-macos9`, `-o`, `--macho`, `--unwind-info`, `--dwarf=frames`, `--check-prefix=PRE`, `-lSystem`, `-lc`, `--icf=all`, `-arch`, `-platform_version`, `--syms`, `--check-prefix=POST`.
- Validation is FileCheck-driven in 2 pipeline step(s).
- The main build signal is command success/failure in the RUN script; there are no explicit CHECK lines in this file.
- Source size is 86 line(s), giving a compact fixture unless generated split-file bodies dominate the file.
