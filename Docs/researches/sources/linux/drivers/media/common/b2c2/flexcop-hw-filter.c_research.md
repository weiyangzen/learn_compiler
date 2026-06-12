# Research: sources/linux/drivers/media/common/b2c2/flexcop-hw-filter.c

## Purpose
This file controls FlexCop transport-stream filtering, MAC filtering, smartcard enablement, and data-receiver state. It is the bridge between DVB demux feed start/stop requests and the chip's PID filter registers.

## Important APIs/Data Structures
- `flexcop_pid_feed_control()` is the exported feed gate used by the DVB demux callbacks.
- `flexcop_set_mac_filter()` and `flexcop_mac_filter_ctrl()` program and enable the hardware MAC filter.
- `flexcop_smc_ctrl()` toggles smartcard support through `ctrl_208.SMC_Enable_sig`.
- `flexcop_pid_control()` routes PID slots 0-5 to named PID registers and slots 6-37 to the indexed extra PID table.
- `fc->feedcount`, `fc->extra_feedcount`, `fc->pid_filtering`, `fc->skip_6_hw_pid_filter`, and `fc->has_32_hw_pid_filter` determine filtering versus full-TS delivery.

## Control Flow
`flexcop_pid_feed_control()` increments or decrements active feed counters, determines whether a feed fits available hardware PID slots, updates PID registers when filtering is enabled, and toggles full-TS streaming when filters are exceeded or PID `0x2000` requests the whole stream. The first active feed enables receive-data and optional bus-specific stream control; the last stopped feed disables receive-data, invokes stream control off, resets block 300, and reinitializes the filters.

## Dependencies
- Register access depends on `fc->read_ibi_reg()` and `fc->write_ibi_reg()`.
- Bitfield names come from `flexcop-reg.h` and the generated `flexcop_ibi_value_*` headers.
- DVB feed metadata comes from `struct dvb_demux_feed`.
- Reset and initialization helpers are provided by other FlexCop files.

## Integration Points
This file is called from the main FlexCop DVB demux start/stop callbacks. Bus-specific drivers can participate through `fc->stream_control`, while MAC programming integrates with adapter MAC discovery during device initialization.

## Risks
- Feed counters are updated arithmetically without local range checks; unbalanced start/stop calls would corrupt streaming decisions.
- `skip_6_hw_pid_filter` changes slot numbering and can unexpectedly force full-TS mode sooner.
- PID `0x2000` is special and bypasses normal PID programming.
- MAC bytes are split across two registers in a non-obvious order.

## Test/Build Signals
- Build signal: this file depends on FlexCop register bitfields and DVB demux structures compiling together.
- Runtime signal: demux feed start/stop should enable and disable `Rcv_Data_sig` only on first and last feed transitions.
- Functional signal: filtered PID capture should avoid full-TS streaming until the hardware filter capacity is exceeded.
