# Research: sources/linux/drivers/tty/serial/stm32-usart.h

## Purpose
This header defines the STM32 USART driver's private register model, capability descriptors, bit fields, constants, buffers, and per-port state. It is the hardware contract consumed by `stm32-usart.c` for STM32F4/F7/H7-style USART blocks.

## Important APIs and Data Structures
`struct stm32_usart_offsets` maps logical USART registers to SoC-specific offsets and uses `UNDEF_REG` for absent registers. `struct stm32_usart_config` records capability flags such as 7-bit data support, RX/TX swap, wakeup, FIFO support, and the USART enable-bit position. `struct stm32_usart_info` combines offsets and capabilities. `struct stm32_port` embeds `struct uart_port` and stores clock, DMA channels and buffers, DMA state, IRQ masks, flow-control flags, FIFO thresholds, wakeup state, receive mask, modem GPIOs, and runtime TX/RX state.

## Control Flow
The header itself has no executable flow, but its definitions drive all major paths in the C file. Probe selects one `stm32_usart_info`, termios uses bit definitions to build CR1/CR2/CR3/BRR/PRESC values, interrupt handling tests ISR bits and writes ICR bits, DMA setup uses RDR/TDR offsets, and console paths poll TXE before writing TDR.

## Dependencies
The definitions assume Linux bit helpers such as `BIT()`, `GENMASK()`, and related field macros are available from the including C file. The state structure depends on serial core, DMA engine, clocks, modem-control GPIOs, and UART/TTY data types included before or by the implementation.

## Integration Points
The public integration point is internal to the STM32 serial driver: platform match data populates `stm32_usart_info`, while `stm32_ports[]` and `stm32_usart_driver` are declared here for use by console code and driver registration. Constants such as `STM32_SERIAL_NAME`, `STM32_MAX_PORTS`, FIFO sizes, DMA buffer lengths, and timeout values shape visible device names and resource sizing.

## Risks
Incorrect offsets or capability flags can break all register access for a compatible. The same status bit names cover F4 SR and F7/H7 ISR registers, so changes must respect generation-specific clearing semantics. Buffer constants are shared by cyclic RX DMA and TX DMA; changing them affects residue logic and memory allocation. `stm32_port` fields are touched from interrupt, DMA callback, console, PM, and termios contexts, so additions must consider locking.

## Test and Build Signals
Build signals are compile success of `stm32-usart.c` with all referenced bit fields and structures. Runtime signals are indirect: correct compatible-specific operation on F4/F7/H7 hardware, valid `ttySTM` port counts, DMA buffer allocation matching `RX_BUF_L`/`TX_BUF_L`, and successful console, wakeup, FIFO, and RS-485 behavior using these constants.
