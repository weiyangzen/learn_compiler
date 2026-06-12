# Research: sources/linux/include/trace/events/spmi.h

## Purpose
This header defines SPMI bus tracepoints for register write/read operations and command operations. It captures opcode, slave ID, address, return status, length, and sampled data bytes.

## Important APIs/data structures
Generated APIs include `trace_spmi_write_begin`, `trace_spmi_write_end`, `trace_spmi_read_begin`, `trace_spmi_read_end`, and `trace_spmi_cmd`. Write begin records opcode, SID, address, length, and outgoing buffer. Write end records opcode, SID, address, and return code. Read begin records opcode, SID, and address; read end records return code, length, and incoming buffer. Command records opcode, SID, and return code.

## Control flow
SPMI core code emits begin events before bus transactions and end events after completion. Dynamic arrays copy write data before transfer and read data after transfer. Command operations without an address use the compact `spmi_cmd` event.

## Dependencies
The header includes `<linux/spmi.h>` and `<linux/tracepoint.h>`. It depends on SPMI opcode/SID/address conventions and callers passing valid buffers for the specified length.

## Integration points
The tracepoints integrate with `drivers/spmi/spmi.c`, PMIC/regulator debugging, ftrace/perf/BPF, and board bring-up workflows. They expose enough information to correlate SPMI bus failures with target SIDs, addresses, and payloads.

## Risks
SPMI payloads can contain power-management or device-control data and may be sensitive. Buffer length is trusted at tracepoint time. Frequent register polling can produce high trace volume. `spmi_cmd` prints the function parameter `ret` directly in `TP_printk`, so formatting should be checked carefully if the entry field is changed.

## Test/build signals
Build signals include successful dynamic-array expansion for read/write buffers and generated `spmi:*` metadata. Runtime signals include begin/end pairs with matching opcode/SID/address and return codes that track SPMI transfer success or failure.
