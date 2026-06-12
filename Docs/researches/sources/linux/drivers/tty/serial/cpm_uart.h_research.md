# Research: sources/linux/drivers/tty/serial/cpm_uart.h

## Purpose
This header provides the shared CPM UART declarations used by `cpm_uart.c`. It selects CPM1 or CPM2 architecture definitions, defines driver constants, describes per-port state, and provides address translation helpers between CPU virtual buffers and CPM-visible DMA addresses.

## Important APIs and Data Structures
`struct uart_cpm_port` is the central data structure for the CPM serial driver. It embeds `struct uart_port` and tracks RX/TX FIFO counts and sizes, SMC/SCC register pointers, SMC/SCC UART parameter RAM pointers, RX/TX buffer descriptor bases and cursors, host buffer pointers, CPM command data, clock/BRG selection, DMA allocation metadata, close wait timing, flags, and six modem-control GPIO slots. Macros define `SERIAL_CPM_MAJOR`, `SERIAL_CPM_MINOR`, `UART_NR`, FIFO sizes, `FLAG_SMC`, `FLAG_CONSOLE`, and GPIO indices.

## Control Flow
The header has no standalone runtime flow, but its inline helpers are part of RX/TX descriptor processing. `cpu2cpm_addr()` validates that a CPU pointer lies inside the allocated CPM UART buffer area, computes its offset, and returns the corresponding DMA address. `cpm2cpu_addr()` performs the inverse mapping for descriptor buffer addresses. Both helpers call `BUG()` if the address is outside the tracked allocation.

## Dependencies
The header depends on Linux platform-device declarations, forward-declared GPIO descriptors, CPM1 or CPM2 architecture headers, and `cpm_muram_addr()` for the `DPRAM_BASE` macro.

## Integration Points
`cpm_uart.c` consumes this header for all per-port state, descriptor sizing, console flags, SMC/SCC detection through `IS_SMC()`, GPIO index conventions, and buffer address conversion. The structure layout couples serial-core state with CPM hardware state and CPM MURAM resources.

## Risks
The address conversion helpers cast pointers and DMA addresses through 32-bit `u32`, reflecting the CPM-era platform assumptions. They intentionally crash on out-of-range addresses, so any allocation metadata corruption or descriptor address mismatch is fatal. Structure fields are tightly coupled to architecture-specific CPM types, so build coverage depends on valid CPM1/CPM2 configuration.

## Test and Build Signals
Build signals include successful inclusion under either `CONFIG_CPM1` or `CONFIG_CPM2`. Runtime validation is indirect through `cpm_uart.c`: descriptor setup must produce addresses accepted by `cpu2cpm_addr()`, descriptor completion must map back through `cpm2cpu_addr()`, and GPIO/modem fields must align with the driver’s modem-control operations.
