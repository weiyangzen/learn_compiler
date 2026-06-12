# Research: sources/linux/drivers/accessibility/speakup/serialio.c

## Purpose
- Implements the legacy ISA/UART transport backend for Speakup synthesizers that talk through fixed serial ports or serial-like internal hardware.
- It supplies the shared `spk_serial_io_ops` callbacks plus generic probing, interrupt setup, byte I/O, timeout handling, and resource release for serial-backed synth drivers.

## Important APIs/Data Structures
- Primary interfaces are `spk_serial_io_ops`, `spk_serial_init()`, `spk_serial_synth_probe()`, `spk_stop_serial_interrupt()`, `spk_serial_synth_immediate()`, and `spk_serial_release()`.
- Important state includes the generated `rs_table[]`, the selected `serstate`, the global timeout counter used by `spk_serial_wait_for_xmitr()`, and the shared `speakup_info.port_tts` hardware base address.

## Control Flow
- Probe paths validate the configured tty index, initialize the UART with `spk_serial_init()`, reserve the I/O region, set baud/divisor/line-control registers, and optionally start an IRQ-driven receive path if the active synth exports `read_buff_add()`.
- During runtime the `spk_io_ops` methods wait for transmit readiness and CTS, move bytes in and out through UART registers, detect repeated timeouts, and deactivate the synth plus restart blocked ttys when the backend decides the hardware is no longer usable.

## Dependencies
- Depends on low-level serial register definitions from the architecture headers, I/O-port allocation helpers, and the Speakup buffering/recovery helpers such as `speakup_start_ttys()` and `synth_request_region()`.
- The IRQ path depends on the active synth module providing a valid `read_buff_add()` callback; otherwise receive interrupts are never requested.

## Integration Points
- Internal synth modules such as `speakup_dtlk.c`, `speakup_keypc.c`, and some probe helpers reuse this transport by embedding `&spk_serial_io_ops` in their `spk_synth` descriptors.
- The backend is also the bridge between Speakup's abstract `spk_io_ops` contract in `spk_types.h` and actual UART register traffic on legacy hardware.

## Risks
- The code is tied to old fixed serial-port tables and directly manipulates I/O ports, so it is sensitive to platform differences and can conflict with other consumers when it forcibly releases and reclaims an already-owned region.
- Timeout handling is global and intentionally punitive: enough transmit stalls cause the synth to be marked dead, which is better than hanging the console path but can surprise users on marginal hardware.

## Test/Build Signals
- Useful runtime signals are probe logs naming the tty or port, successful serial writes, receive interrupts delivering data into synth-specific buffers, and the absence of repeated timeout warnings.
- Build signals are that the serial register definitions, IRQ APIs, and `spk_io_ops` signatures stay consistent with the current kernel interfaces.
