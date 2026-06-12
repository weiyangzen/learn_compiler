# Research: sources/linux/drivers/comedi/drivers/ni_tiocmd.c

## Purpose
`ni_tiocmd.c` adds buffered command support, DMA setup, and interrupt handling on top of the lower-level NI counter core from `ni_tio.c`. It is the piece that lets NI counters participate in Comedi `cmd`-based asynchronous acquisition when a parent driver also provides a MITE DMA channel.

## Important APIs and Data Structures
- Exported entry points are `ni_tio_cmd()`, `ni_tio_cmdtest()`, `ni_tio_cancel()`, `ni_tio_acknowledge()`, `ni_tio_handle_interrupt()`, and `ni_tio_set_mite_channel()`.
- The code works on `struct ni_gpct` plus the subdevice `async` state. It uses `counter->mite_chan` as the DMA linkage point and branches on `counter_dev->variant` for E-series versus M-series/660x behavior.
- Internal helpers include `ni_tio_configure_dma()`, `ni_tio_input_inttrig()`, `ni_tio_input_cmd()`, `ni_tio_cmd_setup()`, `should_ack_gate()`, and `ni_tio_acknowledge_and_confirm()`.

## Control Flow
- `ni_tio_cmdtest()` validates trigger topology. It permits `TRIG_NOW`, `TRIG_INT`, and `TRIG_OTHER` starts universally, and `TRIG_EXT` starts only on variants with counting-mode registers. It also validates gate-source trigger args with NI route tables.
- `ni_tio_cmd()` is the runtime dispatcher. It rejects command execution when no MITE channel is attached, then performs setup and routes read commands to `ni_tio_input_cmd()`. Buffered output commands are explicitly not implemented and fail with `-ENOTSUPP`.
- `ni_tio_input_cmd()` preallocates the Comedi buffer, prepares DMA width based on hardware family, enables counter-side DMA acknowledgments, and either arms immediately or leaves an `inttrig` callback for deferred start.
- `ni_tio_cancel()` disarms the counter, disarms MITE DMA if present, disables DMA-related counter bits, and turns off gate interrupts.
- `ni_tio_handle_interrupt()` acknowledges counter status, converts gate/permanent-stale/DRQ faults into Comedi async events, and then acknowledges the MITE link channel.

## Dependencies
- Includes `ni_tio_internal.h` for register/bit helpers, `mite.h` for DMA control, and `ni_routes.h` for route validation and route-value lookup.
- Relies heavily on Comedi async semantics such as `s->async->cmd`, `COMEDI_CB_OVERFLOW`, `COMEDI_CB_ERROR`, and `comedi_buf_write_alloc()`.

## Integration Points
- Parent NI drivers must call `ni_tio_set_mite_channel()` to make buffered commands possible.
- Trigger arguments that use NI device-global route names are resolved through `ni_get_reg_value()` and `ni_check_trigger_arg()` against `counter_dev->routing_tables`.
- Interrupt service in the parent driver should eventually call `ni_tio_handle_interrupt()` for each relevant counter.

## Risks
- Buffered output is intentionally unsupported, so callers must not assume symmetric read/write command coverage.
- The file comments note incomplete documentation for some start-trigger register values and gate-interrupt behavior on 660x hardware.
- Correct interrupt acknowledgment depends on nuanced variant behavior: E-series may auto-ack gate interrupts through DMA, while 660x may report bogus gate errors.

## Test and Build Signals
- `EXPORT_SYMBOL_GPL()` on all command-path helpers shows this file is expected to be linked by multiple NI board drivers.
- The module description explicitly scopes it to command support, and the code contains many defensive `dev_err()` or `dev_notice()` paths that surface integration mistakes during runtime bring-up.
