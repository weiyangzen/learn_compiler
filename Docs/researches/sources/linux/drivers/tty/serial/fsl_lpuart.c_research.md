# Research: sources/linux/drivers/tty/serial/fsl_lpuart.c

## Purpose
This file implements the Freescale/NXP LPUART serial driver for multiple SoC variants. It supports 8-bit and 32-bit register layouts, little- and big-endian MMIO, up to twelve `ttyLP` ports, interrupt and DMA data paths, RS-485, hardware flow control, console and early console output, runtime PM, system suspend/resume, and SoC-specific reset/wakeup behavior.

## Important APIs and Data Structures
`struct lpuart_port` embeds `struct uart_port` and adds SoC type, clocks, FIFO sizing, RX watermark, DMA channels/descriptors/cookies, scatterlists, a cyclic RX ring buffer, DMA timeout state, wait queue, CS7 tracking, and idle-interrupt capability. `struct lpuart_soc_data` maps OF compatibles to device type, I/O type, register offset, and RX watermark. Two serial-core operation tables split behavior: `lpuart_pops` for the 8-bit layout and `lpuart32_pops` for 32-bit layouts. `lpuart32_read()` and `lpuart32_write()` abstract endian-specific 32-bit register access.

## Control Flow
Probe matches OF data, maps MMIO with any SoC register offset, selects the proper ops and IRQ handler, obtains clocks, resolves the serial alias, enables runtime PM, performs SoC global reset when needed, reads RS-485 configuration, adds the port, and requests the IRQ. Startup discovers FIFO sizes, requests optional DMA channels, configures watermarks and RX/TX engines, and starts DMA where available and not a console. Interrupt handlers dispatch RX/TX for non-DMA paths; DMA paths use TX completion callbacks, cyclic RX DMA callbacks, idle interrupts, or a timer to copy ring-buffered bytes into the TTY layer. Termios paths validate supported frame formats, manage CS7/parity quirks, update masks, recalculate baud divisors, restart RX DMA when baud changes, and program flow-control or RS-485-related registers.

## Dependencies
The file depends on serial core, TTY flip buffers, DMAengine, scatterlists, circular buffers, timers, clocks, platform and OF probing, runtime PM, system PM, pinctrl PM states, RS-485 serial-core helpers, MMIO accessors, field macros, sysrq, and optional console polling.

## Integration Points
The OF table supports `"fsl,vf610-lpuart"`, `"fsl,ls1021a-lpuart"`, `"fsl,ls1028a-lpuart"`, `"fsl,imx7ulp-lpuart"`, `"fsl,imx8ulp-lpuart"`, `"fsl,imx8qxp-lpuart"`, and `"fsl,imxrt1050-lpuart"`. The driver registers `ttyLP` and switches the active console object to 8-bit or 32-bit output depending on the probed port. Early console declarations cover both generic names and OF compatibles, including LS1028A baud programming and i.MX register-offset adjustment. Runtime PM is tied into serial-core PM callbacks and autosuspend, while system suspend configures wakeup interrupts and tears down DMA as needed.

## Risks
The driver has many hardware-specific branches: FIFO depth encoding differs on Layerscape, i.MX variants use a register offset and global reset, i.MX8QXP may use a separate baud clock, and only some variants support DMA idle interrupts. DMA RX buffer sizing depends on baud and frame time and must be restarted on termios changes. Several paths wait for transmit-complete bits and must account for break conditions. Break generation on 32-bit hardware uses TX inversion to avoid documented hardware bugs. Suspend/resume must coordinate DMA teardown, wakeup source programming, console state restoration, and runtime PM clocks.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_FSL_LPUART`, optional `CONFIG_SERIAL_FSL_LPUART_CONSOLE`, optional `CONFIG_CONSOLE_POLL`, DMAengine support, PM support, and OF match data. Runtime signals include successful clock enable, line aliases within twelve ports, correct selection of 8-bit versus 32-bit ops, FIFO sizing, IRQ-driven RX/TX without DMA, DMA channel fallback when unavailable, cyclic RX DMA copy into TTY, RS-485 mode programming, earlycon output for supported compatibles, autosuspend/resume behavior, and wakeup from suspend on active ports.
