# Research: sources/linux/drivers/tty/serial/mxs-auart.c

## Purpose
This file implements the Freescale MXS application UART driver for i.MX23/i.MX28-style AUART blocks and Alphascale ASM9260 variants. It registers up to five `ttyAPP` ports, supports console output, PIO and optional DMA data paths, modem-control GPIO integration, hardware flow control, and variant-specific register offsets.

## Important APIs and Data Structures
- `enum mxs_auart_type` distinguishes `IMX23_AUART`, `IMX28_AUART`, and `ASM9260_AUART`.
- `struct vendor_data` and register-offset arrays abstract Freescale versus ASM9260 MMIO layouts.
- `struct mxs_auart_port` wraps `struct uart_port` and stores flags, previous modem state, clocks, DMA channels/buffers, GPIO modem lines, GPIO IRQs, and per-port device data.
- `mxs_auart_ops` is the serial-core operation table.
- `auart_port[MXS_AUART_PORTS]` backs console lookup.
- DMA helpers use `tx_sgl`, `rx_sgl`, `tx_dma_chan`, `rx_dma_chan`, and per-direction buffers sized to `UART_XMIT_SIZE`.

## Control Flow
Probe allocates a port, requires a `serial` OF alias for the line number, reads RTS/CTS capability, matches the SoC type, obtains clocks, maps MMIO, initializes serial-core fields, requests the main IRQ, initializes modem GPIOs and GPIO IRQs, stores the port for console lookup, deasserts reset, and adds the UART port. Remove reverses serial registration, GPIO IRQs, mapping, and ASM9260 clocks.

Startup enables the functional clock, resets non-console ports, enables UART, enables RX/timeout/CTS interrupts, resets FIFO size, enables FIFO mode, records initial modem-line state, and leaves modem-status IRQs disabled until requested. The IRQ handler acknowledges interrupt bits, handles GPIO modem IRQs, handles CTS changes, drains RX in PIO mode when RX or timeout interrupts occur, and services TX interrupts. TX either starts a serialized DMA transfer from the xmit FIFO or writes PIO bytes while the TX FIFO is not full. RX PIO reads data/status, accounts break/parity/frame/overrun, applies masks, handles sysrq, inserts chars, clears status, and pushes the flip buffer.

Termios builds line-control bits for character size, parity, stop bits, and baud divisor; updates ignore/read masks; toggles RX enable based on CREAD; enables RTS/CTS and, on i.MX28 with hardware RTS/CTS, initializes DMA and enables DMA bits. If DMA RX starts successfully, normal RX interrupts are disabled in favor of DMA callbacks.

## Dependencies
- Linux serial core, TTY flip buffers, console, platform/OF, clocks, DMAEngine, DMA mapping, GPIO descriptor APIs, IRQ APIs, and `serial_mctrl_gpio.h`.
- OF compatibles: `fsl,imx28-auart`, `fsl,imx23-auart`, and `alphascale,asm9260-auart`.
- Console support is guarded by `CONFIG_SERIAL_MXS_AUART_CONSOLE`.

## Integration Points
- Registered through module init as a platform driver named `mxs-auart`; devices appear as `ttyAPP*`.
- Modem-control GPIOs are integrated through `mctrl_gpio_init_noauto()`, `mctrl_gpio_get()`, and `mctrl_gpio_set()`.
- DMA channels are named `rx` and `tx`; DMA is used only when enabled by flow-control conditions and not blocked by GPIO RTS/CTS.
- Line discipline changes to `N_PPS` set `UPF_HARDPPS_CD` and enable modem-status monitoring.

## Risks
- Probe requires a valid `serial` alias; there is no fallback line allocator.
- The driver avoids i.MX23 DMA because of an erratum and disables DMA if RTS/CTS is routed through GPIO, so DMA availability depends on board wiring.
- DMA setup uses multi-step DMAEngine descriptors and manual buffers; partial setup failures must unwind channels and buffers correctly.
- RX DMA callback inserts a byte string based on RXCOUNT but does not perform the detailed per-character error handling used by PIO RX.
- There is a likely line-index cleanup hazard because some error/remove paths use `pdev->id` while probe primarily uses `s->port.line` from OF alias.

## Test and Build Signals
- Build coverage requires the MXS AUART serial driver, platform OF support, and optional DMA/GPIO/console configs for those paths.
- Runtime success signals include `Found APPUART ...`, successful `ttyAPP*` registration, working console output when configured, valid GPIO modem IRQ setup, and DMA debug output when DMA is enabled.
- Failure signals include missing `serial` alias, missing clocks, failed MMIO map, failed main or GPIO IRQ request, failed DMA channel/buffer allocation, and failed `uart_add_one_port`.
