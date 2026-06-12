# Research: sources/linux/drivers/ipack/devices/ipoctal.h

## Purpose
This header provides shared constants and statistics structures for the IP-OCTAL serial driver.

## Important APIs/data structures
The important constants are `NR_CHANNELS`, `IPOCTAL_MAX_BOARDS`, and `MAX_DEVICES`. `struct ipoctal_stats` tracks per-channel receive, transmit, parity, framing, overrun, and break counters consumed by TTY modem/serial statistics paths.

## Control flow
The header has no runtime control flow. It constrains array sizing and statistics layout used by `ipoctal.c`.

## Dependencies
It is a local driver header and does not include other headers directly in the visible content. It relies on C integer types being available from the including source context.

## Integration points
`ipoctal.c` includes this file to size channel arrays, bound board counts, and expose statistics through `TIOCGICOUNT`-style handling.

## Risks
Changing `NR_CHANNELS` or `IPOCTAL_MAX_BOARDS` affects tty minor allocation and board/channel indexing. Statistics fields must remain aligned with the errors and counters reported by the interrupt path.

## Test/build signals
Successful compilation of `ipoctal.c` verifies the header contract. Runtime signals include eight channels per board and sane `icount` values after receive, transmit, and error events.
