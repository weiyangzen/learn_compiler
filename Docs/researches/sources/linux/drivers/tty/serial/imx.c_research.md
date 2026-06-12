# Research: sources/linux/drivers/tty/serial/imx.c

## Purpose
This file implements the Freescale/NXP i.MX UART platform driver. It supports i.MX1 and i.MX21-style UART register layouts, normal serial-core operation, optional console and polling support, DMA-assisted RX/TX, modem GPIOs, RS485 direction control, wakeup, and suspend/resume context save/restore.

## Important APIs and Data Structures
`struct imx_port` embeds `struct uart_port` and adds clocks, device-type data, modem GPIO state, DMA channels and buffers, RS485 hrtimers, cached PM registers, and transmit state. `struct imx_uart_data` distinguishes the `UTS` register offset for i.MX1 versus later UARTs. `imx_uart_pops` is the serial-core callback table. The driver also exposes `imx_uart_console` when console support is enabled and `imx_uart_pm_ops` for system power management.

## Control Flow
`imx_uart_init()` registers the UART driver and platform driver. `imx_uart_probe()` allocates `imx_port`, reads devicetree properties such as `uart-has-rtscts`, `fsl,dte-mode`, signal inversion, and DMA sizing, maps registers, obtains IRQs and clocks, initializes modem GPIOs, configures RS485 defaults, disables interrupts, sets DTE/DCE mode, requests one combined IRQ or three i.MX1 IRQs, stores the port in `imx_uart_ports`, and registers it with serial core. Startup enables clocks, configures FIFO trigger levels, optionally initializes DMA, soft-resets the UART, enables status/RX/TX interrupts or DMA requests, and starts modem polling. Interrupts mask raw status bits against enabled interrupt sources, then dispatch RX, TX, modem, wake, and overrun handling. RX can be PIO via URXD reads or DMA via cyclic buffer callbacks. TX can be interrupt-driven FIFO writes or DMA scatter-gather from the TTY xmit FIFO. RS485 TX moves through `OFF`, `WAIT_AFTER_RTS`, `SEND`, and `WAIT_AFTER_SEND` states using hrtimers. Shutdown drains DMA, disables interrupts, unwinds RS485 state, stops timers, and disables clocks.

## Dependencies
The driver depends on platform devices, devicetree matching, serial core, console/nbcon support, TTY flip buffers, clocks, DMAengine, pinctrl PM states, modem-control GPIO helpers from `serial_mctrl_gpio.h`, hrtimers, timers, and rational baud-rate approximation.

## Integration Points
It binds to `fsl,imx1-uart`, `fsl,imx21-uart`, and `fsl,imx6q-uart`. It integrates with serial core as `ttymxc` major 207/minor 16, with console registration through `uart_console_device`, with DMA channels named `rx` and `tx`, and with system PM through `uart_suspend_port()`/`uart_resume_port()`. Devicetree properties tune RTS/CTS, DTE mode, inversion, RS485, and RX DMA buffering.

## Risks
The highest-risk paths are concurrency between IRQs, DMA callbacks, hrtimers, and shutdown; RS485 direction handling can leave a bus blocked if `tx_state` is not driven back to `OFF`; and register write ordering for UBIR/UBMR is explicitly sensitive to data corruption. DMA RX relies on residue interpretation and cyclic buffer boundaries. Wakeup logic dereferences a TTY device and must match IRQ wake state. DTE mode disables some broken interrupts, so changing modem handling can regress specific i.MX variants. Console writes save/restore UCR registers and must not race normal port use.

## Test and Build Signals
Build coverage comes from `CONFIG_SERIAL_IMX`, optional `CONFIG_SERIAL_IMX_CONSOLE`, `CONFIG_CONSOLE_POLL`, DMAengine, clocks, and OF. Runtime signals include successful probe with aliases `serial0` through `serial7`, working PIO and DMA RX/TX, no RX flood warnings during normal traffic, correct baud recovery and termios updates, RS485 pre/post delays, console output through `ttymxc`, suspend/resume preserving register state, and wake events when the TTY device is wake-capable.
