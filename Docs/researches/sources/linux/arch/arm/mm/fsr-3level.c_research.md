# Research: sources/linux/arch/arm/mm/fsr-3level.c

## Purpose
- Defines the ARM LPAE/3-level fault-status decode tables used by abort handling for instruction and data fault classes under the 3-level descriptor format.

## Important APIs/Data Structures
- `struct fsr_info fsr_info[]` and `ifsr_info[]` tables.
- Table entries encode handler functions, textual names, and signal metadata for data and instruction faults.

## Control Flow
- Like `fsr-2level.c`, this file contributes static dispatch data rather than executable logic.
- The separate instruction-fault table reflects the richer status-space used by 3-level/LPAE fault handling.

## Dependencies
- Depends on the ARM abort subsystem declarations and handler functions from `fault.c`.
- Compiled for the ARM LPAE / 3-level page-table path.

## Integration Points
- Consumed by `fault.c` dispatch entry points when LPAE-style FSR decoding is active.
- Works alongside `fault.h` normalization and the generic abort registration helpers.

## Risks
- Instruction and data abort tables must stay in sync with the architecture fault-status encoding; copy-paste drift can misroute only one class of aborts.
- Debugging misindexed fault tables is difficult because the system still faults, just with the wrong secondary behavior.

## Test/Build Signals
- Build selection depends on the 3-level/LPAE ARM MMU configuration.
- Runtime symptoms include wrong signal names, wrong fault text, or recovery handlers not firing for specific LPAE aborts.
