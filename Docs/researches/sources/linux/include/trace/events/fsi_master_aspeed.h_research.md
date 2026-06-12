# Research: sources/linux/include/trace/events/fsi_master_aspeed.h

## Purpose
`fsi_master_aspeed.h` defines tracepoints for the ASPEED FSI master OPB bridge path, including OPB reads/writes, bridge errors, and CFAM reset.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fsi_master_aspeed`.
- Trace events: `fsi_master_aspeed_opb_read`, `fsi_master_aspeed_opb_write`, `fsi_master_aspeed_opb_error`, `fsi_master_aspeed_cfam_reset`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Payloads include OPB address, size, result/value, OPB status, IRQ status, and CFAM reset master index.

## Control flow
The ASPEED driver emits read/write events around OPB accesses and error events when status/interrupt registers indicate a failed transaction.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; values are supplied by the ASPEED FSI master driver from OPB and interrupt/status registers.

## Integration points
Hooks into the ASPEED BMC FSI master driver for diagnosing low-level host FSI bus access over the OPB bridge.

## Risks
Register snapshots are timing-sensitive; missing a status bit in the trace can obscure why a hardware transaction failed.

## Test/build signals
Build signal is prototype agreement with the ASPEED driver; runtime signal is readable `fsi_master_aspeed` events during OPB operations and CFAM reset.
