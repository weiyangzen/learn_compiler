# Research: sources/linux/arch/powerpc/tools/unrel_branch_check.sh

## Purpose
This script scans the unrelocated early kernel image for relative branches from the interrupt/head region into relocated code, which would be suspicious for low-level entry code before relocation assumptions are valid.

## Important APIs/data structures
- Inputs:
  - `objdump`
  - `nm`
  - `vmlinux`
- Key symbols:
  - `__end_interrupts`
  - `__start_initialization_multiplatform` (explicitly exempted)
- Fixed kernel start address:
  - `kstart=0xc000000000000000`
- Sed pipeline normalizes disassembly into `from:branch:to:sym` tuples.

## Control flow
- Finds the end of the early interrupt region; if absent, exits successfully.
- Finds the known-good initialization target symbol used as an exception.
- Disassembles from `kstart` to `__end_interrupts`, selecting branch instructions only.
- Filters out CTR/LR branches and normalizes objdump formatting differences between GNU and Clang.
- Resolves absolute and relative branch targets, adjusts signed offsets, and reports any target that lands beyond `__end_interrupts` except the allowed initialization branch.
- Exits with success only if no suspicious branches were found.

## Dependencies
- `objdump`, `nm`, `sed`, Bash arithmetic and `printf -v`.
- Assumes the disassembler format matches the normalization rules embedded in the sed script.

## Integration points
- Post-link audit for early boot/interrupt code integrity.
- Complements `head_check.sh`: this script checks suspicious control-flow edges, while `head_check.sh` checks symbol placement.

## Risks
- Disassembly parsing is heuristic and tool-output-sensitive.
- There is a typo in the warning path: `Unkown branch format`.
- The single explicit exemption for `__start_initialization_multiplatform` means any additional legitimate cross-region branches would need script updates.

## Test/build signals
- Pass signal: exits successfully with no warning.
- Warning/fail signal: prints `WARNING: Unrelocated relative branches` followed by offending branch lines and returns nonzero.
