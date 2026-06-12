# Research: sources/linux/drivers/tty/serial/msm_serial.c

## Purpose
This file implements the Qualcomm MSM7x/MSM UART and UARTDM serial driver. It registers up to three `ttyMSM` ports, supports console and early console output, handles both legacy single-character UART and UARTDM packed modes, and optionally uses DMA for UARTDM RX/TX.

## Important APIs and Data Structures
- `struct msm_port` wraps `struct uart_port` and stores clocks, interrupt mask shadow, UARTDM version, break state, and TX/RX DMA state.
- `struct msm_dma` stores a DMA channel, direction, RX buffer or TX scatterlist, cookie, enable bit, and descriptor.
- Register definitions cover classic UART registers, UARTDM registers, interrupt masks, command register opcodes, stale-event programming, FIFO watermarks, and DMA enable bits.
- `struct msm_baud_map` maps hardware CSR divider codes to divisor and RX stale timeout settings.
- `msm_uart_pops` is the serial-core operations table, including optional console-poll methods.
- Static `msm_uart_ports[]` provides three preallocated ports.

## Control Flow
Probe chooses a line from OF alias, platform ID, or an atomic fallback; identifies UARTDM version through a secondary match table; obtains core and optional interface clocks; wires OPP support; records MMIO resource and IRQ; and adds the port to serial core.

Startup enables clocks, programs automatic RFR level, requests TX/RX DMA channels for UARTDM when available, and requests the IRQ. Termios stops active RX DMA, selects and applies a baud rate through `msm_find_best_baud()` and `dev_pm_opp_set_rate()`, programs MR2 framing, programs MR1 hardware flow control, updates status masks/timeouts, and attempts to start RX DMA. Shutdown disables interrupts, releases DMA, disables clocks/OPP rate, and frees the IRQ.

IRQ handling disables UART interrupts, reads MISR, tracks break-start events, handles RX through DMA flushing, UARTDM packed PIO, or classic PIO, handles TX through DMA or PIO, handles delta CTS, restores the saved interrupt mask, and checks sysrq. TX first sends `x_char`, then chooses DMA count constraints based on UARTDM revision or falls back to PIO. RX DMA completion disables the UARTDM DMA bit, handles overrun and break marker state, inserts bytes into TTY, restarts RX DMA, and pushes flip buffers.

## Dependencies
- Linux serial core, TTY flip buffers, console/earlycon, platform/OF, clocks, PM OPP, DMAEngine, DMA mapping, scatterlists, kfifo helpers, wait queues, and Qualcomm ADM DMA peripheral configuration.
- OF compatibles include `qcom,msm-uart`, `qcom,msm-uartdm`, and versioned UARTDM strings `qcom,msm-uartdm-v1.1` through `v1.4`.
- Console code is gated by `CONFIG_SERIAL_MSM_CONSOLE`; poll methods by `CONFIG_CONSOLE_POLL`.

## Integration Points
- Module init registers `msm_uart_driver` and `msm_platform_driver`; module exit unregisters both.
- Early console entries are declared for `qcom,msm-uart` and `qcom,msm-uartdm`.
- UARTDM DMA uses DT DMA channels named `tx` and `rx`, optional `qcom,tx-crci` and `qcom,rx-crci`, and different enable bits for pre-1.4 DM versus 1.4 BAM-style modes.
- Serial devices appear as `ttyMSM*` with port type `PORT_MSM`.

## Risks
- DMA paths are complex and depend on correct stale-event sequencing; the code explicitly avoids known DMA stall cases by disabling UARTDM DMA before flush/reset operations.
- `msm_poll_get_char_dm()` keeps static slop/count state, so console polling has shared state across calls.
- `msm_shutdown()` disables only the core clock directly while startup enabled both core and pclk for UARTDM; power management paths handle both clocks but asymmetry is worth reviewing against current clock ownership.
- OPP and clock-rate changes require dropping and reacquiring the port lock in `msm_set_baud_rate()`, making ordering important.
- The fixed three-port static array can reject valid platform devices if aliases exceed `MSM_UART_NR`.

## Test and Build Signals
- Build coverage requires the MSM serial driver and DMAEngine/QCOM ADM coverage for DMA paths.
- Runtime success signals include `msm_serial: driver initialized`, `msm_serial: detected port #N`, reported `uartclk`, successful `ttyMSM*` registration, working early console, and DMA channel acquisition where expected.
- Failure signals include invalid line number, missing `core` or `iface` clock, invalid OPP table, failed IRQ request, DMA mapping/prep failures with fallback to PIO, and missing MMIO resources.
