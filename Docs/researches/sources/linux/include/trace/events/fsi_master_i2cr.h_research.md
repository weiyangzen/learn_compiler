# Research: sources/linux/include/trace/events/fsi_master_i2cr.h

## Purpose
`fsi_master_i2cr.h` defines tracepoints for FSI-over-I2C recovery/master transactions, status reads, status errors, and I2C transport failures.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fsi_master_i2cr`.
- Trace events: `i2cr_i2c_error`, `i2cr_read`, `i2cr_status`, `i2cr_status_error`, `i2cr_write`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events record I2C bus number, return code, command bytes, target address, data payloads, and 64-bit status values.

## Control flow
The I2CR master emits traces for command writes, data reads, status checks, status errors, and transport-level failures so an operation can be reconstructed across I2C messages.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; semantics depend on the I2CR master command/status format.

## Integration points
Connects the FSI master I2CR driver to tracing for systems where FSI access is tunneled through an I2C controller.

## Risks
Endianness and byte-array formatting matter for command/data interpretation; status-error traces must preserve the raw status before recovery clears it.

## Test/build signals
Compile-time prototype checks plus runtime `events/fsi_master_i2cr/*` output during I2CR reads, writes, and induced I2C errors.
