# Research: sources/linux/drivers/tty/serial/qcom_geni_serial.c

## Purpose
Implements Qualcomm GENI/QUP UART support for both debug console ports and high-speed UART ports. Console-compatible ports use FIFO mode and expose `ttyMSM`; non-console UARTs use GENI DMA mode and expose `ttyHS`. The driver also handles early console, optional console polling, runtime/system power management, device-tree pin swaps, wake IRQs, and RS-485 RTS control.

## Important APIs/Data Structures
`struct qcom_geni_serial_port` wraps `struct uart_port`, `struct geni_se`, FIFO metadata, DMA addresses, an RX buffer, wakeup IRQ, pin-swap flags, RS-485/manual-flow state, and private console/poll caches. `struct qcom_geni_device_data` selects console versus UART behavior, GENI transfer mode, power-domain setup, baud-rate programming, and power-state hooks. The two `uart_ops` tables are `qcom_geni_console_pops` for FIFO console operation and `qcom_geni_uart_pops` for DMA UART operation. Major entry points include `qcom_geni_serial_probe()`, `qcom_geni_serial_port_setup()`, `qcom_geni_serial_isr()`, `qcom_geni_serial_set_termios()`, `geni_serial_set_rate()`, `geni_serial_set_level()`, and the early-console setup path.

## Control Flow
Module init registers the console UART driver, the high-speed UART driver, and the platform driver. Probe resolves OF match data, allocates or reuses a port line, maps resources, initializes GENI resources or power domains, allocates DMA RX storage for non-console ports, requests the IRQ with `IRQ_NOAUTOEN`, reads RS-485 mode, configures wake IRQs, enables runtime PM, and adds the UART port. Startup loads/selects UART firmware if needed, configures packing, FIFO depths, pin swaps, GENI mode, starts RX through the selected ops table, and enables the IRQ. The ISR clears GENI and DMA interrupt status, accounts parity/break/overrun events, routes TX/RX to FIFO or DMA handlers, restarts RX DMA after each buffer, and wakes writers when the xmit FIFO falls below the threshold.

## Dependencies
Depends on Linux serial core, tty flip buffers, platform-device and OF matching, PM runtime, PM domains, OPP, wake IRQ support, Qualcomm GENI SE helpers, Qualcomm interconnect bandwidth helpers, DMA helpers exposed through `geni_se_*`, and optional console/earlycon configuration. Device-tree compatibles select `qcom,geni-debug-uart`, `qcom,geni-uart`, and SA8255P variants.

## Integration Points
Integrates with serial core through two `uart_driver` instances and two `uart_ops` tables. It registers `OF_EARLYCON_DECLARE(qcom_geni, "qcom,geni-debug-uart", ...)`, supports console write/read polling when enabled, and uses `uart_get_rs485_mode()` plus `uport->rs485_config` for RS-485. OF aliases `serial` and legacy `hsuart` determine line assignment for non-console ports, while optional DT properties `rx-tx-swap` and `cts-rts-swap` program the IO macro.

## Risks
The driver has separate FIFO and DMA paths with shared ISR status handling, so regressions can affect only console or only high-speed UARTs. TX/RX cancellation relies on polling GENI command completion or abort bits, with fallback abort/reset paths that can drop data if the state machine stalls. DMA RX always uses a fixed 2048-byte buffer and immediately re-prepares it; unprep/reprep ordering is sensitive to interrupt status. SA8255P uses performance-level OPP programming rather than direct clock dividers, so match-data errors can break baud setup. Suspend/resume and console paths alter interconnect tags and lock behavior, which is risky around oops, no-console-suspend, and earlycon contexts.

## Test/Build Signals
Build coverage depends on `CONFIG_SERIAL_QCOM_GENI`, `CONFIG_SERIAL_QCOM_GENI_CONSOLE`, and `CONFIG_CONSOLE_POLL`. Runtime signals include successful OF probe for console and non-console compatibles, `ttyMSM`/`ttyHS` registration, boot and early console output, DMA TX/RX completion interrupts, FIFO console RX/TX, baud changes across low and high rates, CRTSCTS/manual RTS behavior, RS-485 RTS polarity before and after send, wake IRQ setup, runtime suspend/resume, and system suspend/resume with console enabled.
