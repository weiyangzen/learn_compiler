# Research: sources/linux/drivers/tty/serial/cpm_uart.c

## Purpose
This file implements the core serial driver for Freescale/Motorola CPM SCC and SMC UART channels. It bridges serial core to CPM communication processors using CPM buffer descriptors, dual-port RAM allocation, SCC/SMC parameter RAM setup, optional GPIO modem-control lines, console output, and poll/debug hooks.

## Important APIs and Data Structures
The main state is `struct uart_cpm_port`, defined in `cpm_uart.h`, with embedded `uart_port`, SCC/SMC register and parameter-RAM pointers, RX/TX buffer descriptor rings, coherent data buffers, CPM command metadata, baud clock/BRG selection, and modem GPIO descriptors. `cpm_uart_pops` is the serial-core callback table. `cpm_uart_ports[UART_NR]` stores up to six ports. Core helpers include `cpm_uart_allocbuf()`, `cpm_uart_initbd()`, `cpm_uart_init_scc()`, `cpm_uart_init_smc()`, `cpm_uart_tx_pump()`, and `cpm_uart_int_rx()`.

## Control Flow
Probe assigns a port index, maps the OF IRQ, initializes the CPM port from devicetree, and adds it to `cpm_reg`. `cpm_uart_init_port()` resolves clock or BRG properties, CPM command property, MMIO and parameter RAM, SCC versus SMC mode, FIFO sizes, GPIOs, and then requests/configures the CPM port. Startup disables RX for non-console ports, reinitializes descriptors, resets SCC/SMC state, requests the interrupt, and enables RX and channel engines. The IRQ handler reads and clears SMC or SCC event registers, handles break events, drains completed RX descriptors into the TTY layer, and refills TX descriptors. Shutdown frees the IRQ, waits for TX descriptors to clear, disables engines for non-console ports, stops TX through CPM commands, and reinitializes descriptors.

## Dependencies
This driver depends on CPM1/CPM2 architecture headers, CPM MURAM allocation and commands, big-endian MMIO helpers, DMA/coherent memory APIs, OF address/IRQ/platform support, GPIO descriptor APIs, clocks, serial core, TTY flip buffers, sysrq, and optional PowerPC `udbg` early debug integration.

## Integration Points
The platform driver matches `"fsl,cpm1-smc-uart"`, `"fsl,cpm1-scc-uart"`, `"fsl,cpm2-smc-uart"`, and `"fsl,cpm2-scc-uart"`. It registers `ttyCPM` with major 204 and minor 46. Console setup scans devicetree serial nodes, initializes the selected CPM channel early, allocates console-safe buffers, and can bind `udbg` poll functions. Devicetree properties `clock`, `fsl,cpm-brg`, and `fsl,cpm-command` are hard requirements for channel configuration.

## Risks
The driver contains several architecture-specific assumptions around CPM MURAM, parameter RAM relocation, virtual-to-DMA translation, and buffer descriptor ownership. The address conversion helpers call `BUG()` if buffers fall outside the allocated region. Console allocation uses special paths, including CPM MURAM for CPM1 and `virt_to_bus()` for non-CPM1 console buffers. RX descriptor handling returns early if the TTY flip buffer lacks room, relying on later interrupts or timeouts. Incorrect devicetree command/BRG/pram data can leave the CPM channel misprogrammed.

## Test and Build Signals
Build signals include CPM1 or CPM2 architecture support, `CONFIG_SERIAL_CPM`, optional `CONFIG_SERIAL_CPM_CONSOLE`, and optional `CONFIG_CONSOLE_POLL`. Runtime signals include MURAM descriptor allocation, coherent RX/TX data buffers, valid SCC/SMC event interrupts, TTY data flow through `ttyCPM`, baud changes via BRG or clock rate, GPIO modem-control behavior, console output, and poll/debug input/output when configured.
