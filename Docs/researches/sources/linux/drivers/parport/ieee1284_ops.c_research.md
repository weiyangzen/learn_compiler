# Research: sources/linux/drivers/parport/ieee1284_ops.c

## Purpose

This file implements generic software IEEE 1284 transfer operations for parport low-level drivers. It provides fallback compatibility, nibble, byte, ECP, and EPP routines that manipulate parport data, status, and control lines when hardware-specific implementations are unavailable or explicitly bypassed.

## Important APIs/Data Structures

- Compatibility write: `parport_ieee1284_write_compat()`.
- Reverse reads: `parport_ieee1284_read_nibble()` and `parport_ieee1284_read_byte()`.
- ECP helpers: `ecp_forward_to_reverse()`, `ecp_reverse_to_forward()`, `parport_ieee1284_ecp_write_data()`, `parport_ieee1284_ecp_read_data()`, and `parport_ieee1284_ecp_write_addr()`.
- EPP helpers: `parport_ieee1284_epp_write_data()`, `parport_ieee1284_epp_read_data()`, `parport_ieee1284_epp_write_addr()`, and `parport_ieee1284_epp_read_addr()`.
- All public transfer routines share the parport operation signature with `(struct parport *port, buffer, len, flags)` and return a transferred byte count.

## Control Flow

- Compatibility writes wait for `BUSY` and `ERROR` readiness, pulse `STROBE` for each byte, optionally release and reclaim the current device while waiting, and stop on timeout, signal, or peripheral status error.
- Nibble and byte reads perform IEEE 1284 reverse-channel handshakes using `AUTOFD`, `ACK`, and data/status reads, then update reverse-idle or host-busy-data-available phases.
- ECP writes switch to forward direction if necessary, send data or command bytes with `STROBE`/`BUSY` handshakes, and attempt host-transfer recovery on stalls.
- ECP reads switch to reverse direction, process command bytes, handle run-length encoded data when present, and stop before unsupported channel commands.
- EPP routines set an idle state, then use `AUTOFD` for data cycles or `SELECT` for address cycles while polling/waiting on `BUSY`.

## Dependencies

- Core parport accessors, control/status constants, and IEEE 1284 phase constants from `<linux/parport.h>`.
- Wait helpers from `ieee1284.c`, especially `parport_wait_peripheral()`, `parport_poll_peripheral()`, and `parport_wait_event()`.
- Kernel delay, scheduling, signal, and module export APIs.
- Advanced reverse/ECP paths are conditionally active under `CONFIG_PARPORT_1284`.

## Integration Points

- Low-level drivers place these functions in their `struct parport_operations` tables as generic fallbacks.
- `parport_write()` and `parport_read()` in `ieee1284.c` call these routines for software-emulated EPP/ECP modes or for default compatibility/nibble/byte support.
- The routines update `port->physport->ieee1284.phase`, so they cooperate with negotiation, termination, and interrupt handling in the core file.

## Risks

- These routines are timing-sensitive and rely on fixed microsecond delays and status-line sequencing.
- Some code paths return partial counts rather than errno on timeout or signal, so callers must treat short transfers as meaningful.
- ECP RLE handling accepts illegal RLE use in non-RLE mode with a warning, preserving compatibility but weakening strict protocol enforcement.
- EPP software cycles use very short polling windows and may fail on slow or marginal devices.
- Fallback behavior under `CONFIG_PARPORT_1284` disabled returns zero for advanced reads/writes, which can mask missing feature support if not checked.

## Test/Build Signals

- Build signal: exported symbols must satisfy low-level drivers that reference generic operation callbacks.
- Transfer signal: compatibility writes should pulse strobe once per byte and return the exact count accepted by the peripheral.
- Reverse-read signal: nibble and byte reads should leave the phase in reverse idle when no more data is available.
- ECP/EPP signal: hardware without specialized callbacks can still perform software-emulated cycles, but short counts and debug timeouts indicate handshake problems.
