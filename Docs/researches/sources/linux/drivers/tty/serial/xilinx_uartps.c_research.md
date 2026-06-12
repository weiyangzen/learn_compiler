# Research: sources/linux/drivers/tty/serial/xilinx_uartps.c

## Purpose
Implements the Cadence UART used by Xilinx Zynq/ZynqMP platforms, exposing serial devices named `ttyPS`. It supports interrupt-driven RX/TX, baud divisor search, modem control, RS485 RTS timing, optional RTS GPIO, console and earlycon output, RX byte-status quirks, clock-rate notifications, runtime/system PM, reset control, and OF platform binding.

## Important APIs/Data Structures
`struct cdns_uart` is the private per-port state: serial port pointer, UART/APB clocks, current baud, clock notifier, quirk flags, CTS override, optional RTS GPIO, RS485 TX state, hrtimer, and reset controller. `struct cdns_platform_data` carries quirk flags such as `CDNS_UART_RXBS_SUPPORT`. Important functions include `cdns_uart_handle_rx()`, `cdns_uart_handle_tx()`, `cdns_uart_isr()`, `cdns_uart_calc_baud_divs()`, `cdns_uart_set_termios()`, `cdns_uart_startup()`, `cdns_uart_shutdown()`, `cdns_rs485_config()`, `cdns_uart_probe()`, and `cdns_uart_remove()`.

## Control Flow
The platform driver is registered at `arch_initcall()`. Probe lazily registers the shared `uart_driver`, reads the `serial` alias as line number, applies OF quirk data, gets clocks and optional reset, enables clocks, obtains MMIO/IRQ resources, registers a clock-rate notifier, initializes a dynamically allocated `uart_port`, reads RS485 mode and optional RTS GPIO, enables PM runtime/autosuspend, handles console-port assignment, optionally initializes RS485 receive state, and calls `uart_add_one_port()`.

Startup deasserts reset, disables and resets TX/RX, applies default mode, programs RX watermark and timeout module parameters, clears interrupts, requests the IRQ, and enables RX interrupts plus break support when RXBS is available. The ISR acknowledges active status, services TX-empty first, masks RX status through serial-core masks, and drains RX unless hardware RX is disabled. TX fills the FIFO from serial-core kfifo and uses hrtimers to delay RTS transitions for RS485 before and after transmission.

## Dependencies
Depends on serial core, tty flip buffers, platform/OF, MMIO, IRQ, common clock and clock notifier APIs, PM runtime, GPIO descriptors, reset controls, hrtimers, console/earlycon infrastructure, and serial RS485 helpers. OF compatibles include `xlnx,xuartps`, `cdns,uart-r1p8`, `cdns,uart-r1p12`, and `xlnx,zynqmp-uart`.

## Integration Points
Registers dynamic-major `ttyPS` ports with up to 16 lines. Early console declarations support the same Cadence/Xilinx compatibles. Console support uses a static `console_port`. RS485 integrates through `port->rs485_config`, `uart_get_rs485_mode()`, and `port->rs485_supported`. PM hooks call `uart_suspend_port()`/`uart_resume_port()` and runtime clock gating. `cts-override` in OF forces modem status to report CTS/DSR/CAR.

## Risks
`instances` is incremented only after successful add; probe error paths unregister the shared driver when `instances` is zero, so multiple simultaneous probe failures/successes depend on careful ordering. RX status handling has separate paths for RXBS and non-RXBS hardware; break/framing interpretation can differ by quirk. Clock-rate changes temporarily disable TX/RX and reject rates that cannot produce the current baud. RS485 state relies on hrtimer cancellation during shutdown/config changes. Module parameters `rx_trigger_level` and `rx_timeout` are documented with valid ranges but are not clamped in this file.

## Test/Build Signals
Build depends on Xilinx PS UART config and optional console/common-clock/PM support. Runtime signals include `ttyPS*` registration, earlycon/console output, IRQ RX/TX activity, baud accuracy from divisor search, clock-rate notifier behavior, PM autosuspend/resume clock gating, RS485 RTS delay behavior, `cts-override` behavior, RXBS error accounting on ZynqMP-compatible hardware, and clean remove with notifier unregister, reset assert, and driver unregister after last instance.
