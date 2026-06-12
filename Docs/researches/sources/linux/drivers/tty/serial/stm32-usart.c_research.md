# Research: sources/linux/drivers/tty/serial/stm32-usart.c

## Purpose
This file implements the STMicroelectronics STM32 USART/UART serial-core driver. It supports multiple STM32 register layouts, interrupt-driven and DMA-backed RX/TX, RS-485 direction control, modem-control GPIOs, console and early console output, runtime PM, system suspend/resume, FIFO thresholds, wakeup from low power, and devicetree-based platform registration.

## Important APIs and Data Structures
The driver centers on `struct stm32_port`, declared in `stm32-usart.h`, embedded in the static `stm32_ports[]` array. Per-family `struct stm32_usart_info` instances describe register offsets and hardware capabilities for STM32F4, STM32F7, and STM32H7. The exported behavior is through `stm32_uart_ops`, `stm32_usart_driver`, and `stm32_serial_driver`. Important callbacks include `stm32_usart_startup()`, `stm32_usart_shutdown()`, `stm32_usart_set_termios()`, `stm32_usart_interrupt()`, DMA helpers, RS-485 config hooks, console callbacks, and PM callbacks.

## Control Flow
Probe resolves the serial alias, match data, optional DMA channels, MMIO resource, IRQ, clock, FIFO thresholds, modem GPIOs, wakeup configuration, and then registers the UART port. Startup requests the IRQ, flushes RX FIFO, starts RX DMA if available, and enables RX plus receive interrupts. Interrupt handling processes RS-485 transmit-complete direction changes, receiver timeout, wakeup events, RX via PIO or DMA flushing, TX empty events, and DMA timeout flushing. TX chooses DMA when configured, falls back to PIO on DMA setup failure, and coordinates TC interrupts for software RS-485 RTS. Termios programming stops the port, computes word length, parity, stop bits, oversampling, BRR/prescaler, FIFO thresholds, flow control, DMA request bits, RS-485 timings, and wakeup mode before re-enabling the USART.

## Dependencies
This file depends on Linux serial core, tty flip buffers, DMA engine, clocks, runtime PM, wake IRQ support, pinctrl PM states, devicetree matching, platform devices, GPIO modem-control helpers, console/earlycon infrastructure, and STM32 register definitions from `stm32-usart.h`.

## Integration Points
The driver binds devicetree compatibles `st,stm32-uart`, `st,stm32f7-uart`, and `st,stm32h7-uart`; exposes `ttySTM` ports; consumes `serial` aliases, `rx`/`tx` DMA channels, `rx-threshold`, `tx-threshold`, `rx-tx-swap`, `wakeup-source`, RTS/CTS properties, RS-485 properties, and modem GPIOs. It integrates with kernel consoles through `CONFIG_SERIAL_STM32_CONSOLE` and earlycon through `CONFIG_SERIAL_EARLYCON`.

## Risks
The register layout is family-dependent, so using an undefined offset or wrong compatible can corrupt configuration. DMA paths are sensitive to residue accounting, pause/resume states, and error fallback. RS-485 uses both hardware DE bits and software GPIO RTS, so polarity and TC interrupt ordering matter. Low-power wakeup temporarily disables DMA and drains pending data, which can lose data if locking or FIFO flushing is changed carelessly. Baud selection must handle unsupported clocks and prescaler-less F4/F7 parts.

## Test and Build Signals
Build coverage comes from `CONFIG_SERIAL_STM32`, optional `CONFIG_SERIAL_STM32_CONSOLE`, `CONFIG_SERIAL_EARLYCON`, and `CONFIG_CONSOLE_POLL`. Runtime signals include successful `ttySTM*` registration, expected interrupt-mode fallback when DMA is unavailable, correct console output, RX/TX under PIO and DMA, RS-485 RTS/DE timing, suspend/resume wake events, and termios changes across baud, parity, stop-bit, FIFO, and flow-control modes.
