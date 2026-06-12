# Research: sources/linux/arch/sparc/prom/console_32.c

## Purpose
Provides SPARC32 PROM console output routines that work across older PROM revisions.

## Important APIs/Data Structures
- Internal helper: `prom_nbputchar()`.
- Public writer: `prom_console_write_buf()`.

## Control Flow
- `prom_nbputchar()` grabs `prom_lock`, selects the correct PROM nonblocking output entry point for the active firmware version, restores current-task state, and returns whether one byte was accepted.
- `prom_console_write_buf()` loops until every byte is successfully written.

## Dependencies
- Depends on `prom_lock`, `romvec`, `prom_vers`, and `restore_current()`.

## Integration Points
- Used by `printf.c` for early PROM-backed output on SPARC32.

## Risks
- The writer busy-waits on nonblocking output and can spin indefinitely on unsupported or nonresponsive firmware.

## Test/Build Signals
- Runtime signal is visible early-console output through the active PROM device.
