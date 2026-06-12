# Research: sources/linux/drivers/tty/serial/sh-sci.c

## Purpose

`sh-sci.c` implements the SuperH/Renesas SCI serial driver family, covering simple SCI ports, FIFO-based SCIF/SCIFA/SCIFB ports, HSCIF ports, selected RZ variants, and optional RSCI integration. It binds the hardware to Linux serial core as `ttySC`, supports console and earlycon paths, optional DMA, sysfs FIFO tuning, modem GPIOs, runtime PM, reset controls, and device-tree or platform-data probing.

## Important APIs/Data Structures

- Register enum values (`SCSMR`, `SCBRR`, `SCSCR`, `SCxSR`, `SCFCR`, `SCFDR`, and others) index the per-port register maps in `sci_port_params`.
- Status/control bit definitions describe SCI and SCIF-family transmit, receive, break, parity, frame, overrun, FIFO, pin-control, and clock-selection behavior.
- `sci_port_params[]` is the central hardware description table. Each entry defines register offsets/widths, FIFO size, overrun register and mask, sampling-rate mask, error masks, clear values, and common control/status register IDs for a register layout.
- `sci_ports[SCI_NPORTS]` is the global port table, tracked by `sci_ports_in_use`.
- `sci_uart_ops` is the serial-core `uart_ops` implementation. `sci_port_ops` is the internal operation table used by standard SCI logic and shared with earlycon/RSCI setup.
- DMA state is stored in `struct sci_port` members declared in `sh-sci-common.h`, with TX workqueue handling and RX hrtimer timeout handling when `CONFIG_SERIAL_SH_SCI_DMA` is enabled.
- `of_sci_match[]` maps Renesas-compatible strings to `struct sci_of_data` instances selecting port type, register type, params, and ops.

## Control Flow

Module init registers a platform driver; the `uart_driver` is registered lazily in `sci_probe_single()` the first time a port probes. Probe accepts either device-tree data through `sci_parse_dt()` or legacy platform data. DT parsing gets reset controls, deasserts reset, chooses a serial alias or free slot, records RTS/CTS capability, and assigns match-data ops and params. `sci_init_single()` fills the `uart_port`, maps IRQ resources into named interrupt slots, handles muxed IRQ fallback, chooses default FIFO trigger levels, initializes clock handles, and sets flags/type/fifo size.

Startup requests DMA if available, then requests either split IRQs or a muxed IRQ. RX IRQs can switch between PIO and DMA, schedule FIFO timeout behavior, and call the selected receive operation. TX IRQs call the transmit operation under the port lock. Error and break IRQs update serial counters, push TTY error markers, clear hardware status, and may kick TX. Shutdown disables RX/TX, clears final control state, cancels DMA timers/FIFO timers, frees IRQs, and releases DMA channels.

Termios programming chooses character size, parity, stop bits, baud source, and sampling rate. It compares optional external clock, BRG external/internal clocks, and functional-clock BRR calculations, then programs SCDL/SCCKS, SCSCR, SCSMR, SCBRR, HSSRR sampling controls, FIFO controls, pin controls, auto-RTS/CTS, receive timeout parameters, and RX enable based on `CREAD`. Console writes save/modify control bits, poll characters out, wait for sent status bits, and restore control state.

## Dependencies

The driver depends on serial core, tty flip buffers, platform devices, OF matching, runtime PM, reset control, clocks, optional DMA engine and scatterlist APIs, timers/hrtimers, `serial_mctrl_gpio`, `rsci.h`, and the shared declarations in `sh-sci-common.h`. SuperH-specific early platform support is gated by `CONFIG_SUPERH`; DMA code is gated by `CONFIG_SERIAL_SH_SCI_DMA`; earlycon code is gated by `CONFIG_SERIAL_SH_SCI_EARLYCON`.

## Integration Points

Serial-core integration is through `sci_uart_driver`, `sci_uart_ops`, and `uart_add_one_port()`. Device-tree integration is through `of_sci_match[]` and aliases under `serial`. Runtime PM integration wraps clock enable/disable in `sci_port_enable()` and `sci_port_disable()`. Reset integration deasserts reset on probe and asserts through devm cleanup or suspend. Modem-control GPIOs are initialized by `mctrl_gpio_init()`. Sysfs integration creates `rx_fifo_trigger` and `rx_fifo_timeout` attributes for FIFO ports. Early console integration uses `OF_EARLYCON_DECLARE()` for SCI/SCIF/SCIFA/SCIFB/HSCIF compatibles and reuses `serial_console_write()`.

## Risks

The file has a broad hardware matrix, so register-map or clear-mask changes can regress only one SCI variant. IRQ handling must preserve muxed and split interrupt behavior, especially the SCI/RSCI BRI/TEI shuffle. DMA dynamically switches RX/TX paths between DMA and PIO, so races around disabled IRQs, hrtimer callbacks, and channel invalidation are high risk. Clock/baud selection balances several sources and sampling rates; changes can silently degrade baud accuracy. Earlycon reuse of `sci_ports[0]` interacts with normal probe and runtime PM, making alias mismatches and `keep_bootcon` scenarios sensitive.

## Test/Build Signals

Build with and without `CONFIG_SERIAL_SH_SCI_DMA`, `CONFIG_SERIAL_SH_SCI_CONSOLE`, `CONFIG_SERIAL_SH_SCI_EARLYCON`, `CONFIG_SERIAL_RSCI`, and `CONFIG_SUPERH` to cover the conditional paths. Runtime validation should check DT probe, legacy platform-data probe if relevant, console output, earlycon handoff, RX/TX PIO, RX/TX DMA fallback, FIFO sysfs attributes, RTS/CTS handling, suspend/resume with console suspend disabled/enabled, and reset-control behavior. Baud-rate tests should cover functional clock, external SCK, and BRG-capable variants where hardware is available.
