# Research: sources/linux/arch/mips/dec/kn02xa-berr.c

## Purpose
- Handles parity/time-out bus errors for KN02-BA and KN02-CA family systems that use the `MER`/`EAR` style memory-error reporting.

## Important APIs and Data Structures
- Main entry points are `dec_kn02xa_be_handler()`, `dec_kn02xa_be_interrupt()`, and `dec_kn02xa_be_init()`.
- `dec_kn02xa_be_backend()` decodes `MER` lane-status bits and `EAR` address information and returns a `MIPS_BE_*` policy result.

## Control Flow
- Initialization enables the KN4K memory-board EE bit when needed and clears stale firmware error state.
- Error handling acknowledges immediately, classifies accesses below 256MB as memory parity and higher addresses as TURBOchannel timeouts, logs lane status for memory faults, and returns fixup or fatal disposition.
- Interrupt context escalates non-discard cases into a fatal die path.

## Dependencies
- Depends on KN02XA/KN02CA register definitions, CPU type checks for KN4K behavior, and MIPS trap/interrupt helpers.

## Integration Points
- Selected by `dec/setup.c` for 3min/maxine class machines.

## Risks
- The simple address split between memory and TC is a platform convention; if address decoding changes, error classification will mislead diagnosis.

## Test/Build Signals
- Signals include preserved ARC interrupt state during acknowledgment and sensible lane-status logs for induced parity faults.
