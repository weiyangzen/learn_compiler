# Research: sources/linux/arch/sparc/prom/console_64.c

## Purpose
Implements SPARC64 PROM console writes by issuing the IEEE-1275 `write` service through the direct command interface.

## Important APIs/Data Structures
- Internal service wrapper: `__prom_console_write_buf()`.
- Public byte-stream writer: `prom_console_write_buf()`.

## Control Flow
- The internal helper fills an argument array for the `write` service, sends it via `p1275_cmd_direct()`, and returns the number of bytes firmware accepted.
- The outer loop retries until all bytes are sent.

## Dependencies
- Depends on `prom_stdout`, `p1275_cmd_direct()`, and the 64-bit PROM command convention.

## Integration Points
- Supplies the low-level output path used by `prom_write()` and `prom_printf()` on SPARC64.

## Risks
- This code trusts firmware to report partial progress correctly; the pointer-advance logic is subtle enough that it deserves careful auditing whenever the loop changes.

## Test/Build Signals
- Runtime signal is reliable early PROM console output on SPARC64 machines.
