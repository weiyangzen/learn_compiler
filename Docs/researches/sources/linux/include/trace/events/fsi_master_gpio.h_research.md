# Research: sources/linux/include/trace/events/fsi_master_gpio.h

## Purpose
`fsi_master_gpio.h` defines tracepoints for bit-banged GPIO FSI master signaling, including input/output bitstreams, breaks, clocks, CRC failures, and address command forms.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fsi_master_gpio`.
- Trace events: `fsi_master_gpio_in`, `fsi_master_gpio_out`, `fsi_master_gpio_clock_zeros`, `fsi_master_gpio_break`, `fsi_master_gpio_crc_cmd_error`, `fsi_master_gpio_crc_rsp_error`, `fsi_master_gpio_poll_response_busy`, `fsi_master_gpio_cmd_abs_addr`, `fsi_master_gpio_cmd_rel_addr`, `fsi_master_gpio_cmd_same_addr`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Payloads record master index, bit count, message value, clock count, response tag/CRC/data, and command/address fields.

## Control flow
The GPIO master emits events as it clocks bits in and out, generates break/zero-clock sequences, polls for responses, and chooses absolute/relative/same-address command encodings.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads are supplied by the GPIO FSI master bit-banging state machine.

## Integration points
Supports board-level FSI debugging where GPIO timing and wire framing are the likely failure points.

## Risks
Large bitstream values are compacted into integer fields, so interpretation depends on the surrounding bit count and protocol phase.

## Test/build signals
Build validates tracepoint arguments; runtime signal is coherent `fsi_master_gpio` input/output and command events while performing FSI reads or writes.
