# Research: sources/linux/drivers/tty/serial/ucc_uart.c

## Purpose
Implements Freescale QUICC Engine UCC slow-channel UART support as serial-core devices named `ttyQE`. It manages QE/UCC UART parameter RAM, RX/TX buffer descriptor rings, coherent DMA buffers, BRG clock programming, optional Soft-UART microcode loading, OF platform binding, and interrupt-driven tty integration.

## Important APIs/Data Structures
`struct ucc_uart_pram` mirrors the QE UART parameter RAM, including standard UCC slow fields and Soft-UART-only shadow/state fields. `struct uart_qe_port` embeds `struct uart_port` and carries UCC register pointers, `ucc_slow_info`, private UCC state, OF node, UCC number, RX/TX BD ring metadata, coherent buffer memory, and current RX/TX descriptors. The main serial operations are `qe_uart_startup()`, `qe_uart_shutdown()`, `qe_uart_set_termios()`, `qe_uart_start_tx()`, `qe_uart_stop_tx()`, `qe_uart_stop_rx()`, `qe_uart_break_ctl()`, `qe_uart_request_port()`, and `qe_uart_release_port()`.

## Control Flow
Module init registers `ucc_uart_driver` and the OF platform driver. Probe optionally initializes Soft-UART firmware handling, allocates a `uart_qe_port`, parses OF resources and properties (`reg`, `cell-index`/`device-id`, `rx-clock-name`, `tx-clock-name`, `port-number`, QE `brg-frequency`), fills `ucc_slow_info`, and calls `uart_add_one_port()`. Serial-core configuration calls `qe_uart_request_port()`, which initializes the UCC slow channel and allocates coherent RX/TX data buffers.

Startup verifies Soft-UART firmware if needed, initializes RX/TX BDs, programs parameter RAM and GUMR/UPSMR state in `qe_uart_init_ucc()`, requests the shared IRQ, enables RX interrupts, and enables the UCC. RX interrupts walk completed RX BDs, copy characters to the tty flip buffer, account break/parity/frame/overrun conditions, then re-mark descriptors empty. TX pumps serial-core kfifo data into available TX BDs, marks descriptors ready, advances the ring, and disables TX interrupts once the software buffer drains.

## Dependencies
Depends on serial core, tty flip buffers, OF address/IRQ helpers, coherent DMA allocation, firmware loading, PowerPC SOC revision access for Soft-UART firmware names, and QUICC Engine APIs from `soc/fsl/qe/ucc_slow.h` and `soc/fsl/cpm.h`. It relies on big-endian QE register/BD accessors.

## Integration Points
Registers major `204`, minor `46`, up to four `ttyQE` ports. Binds OF compatibles of type `serial` with `compatible = "ucc_uart"` and `fsl,t1040-ucc-uart`. Integrates with QE firmware via `qe_get_firmware_info()`, `request_firmware_nowait()`, and `qe_upload_firmware()`. Serial-core add/remove owns the tty-facing lifecycle; OF node references and platform driver data tie each port to device tree.

## Risks
Soft-UART firmware loading is asynchronous; opening a port before `firmware_loaded` becomes true fails. The global `soft_uart` and `firmware_loaded` flags apply process-wide, not per port. Address translation helpers call `BUG()` if BD buffer pointers fall outside the coherent allocation, making corruption fatal. RX can stop processing a BD when tty buffer space is insufficient and relies on a later interrupt to retry. Probe error paths must balance OF node references and allocated port memory carefully.

## Test/Build Signals
Build requires QE/UCC support and matching architecture headers; Soft-UART SOC detection is PPC32-specific. Runtime signals include successful `uart_register_driver()`, OF parse success, `/dev/ttyQE*` creation, firmware request/upload messages for Soft-UART, coherent DMA allocation, IRQ events for RX/TX/break, BRG baud changes in termios, and clean DMA/UCC release during port removal.
