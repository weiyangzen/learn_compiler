# Research: sources/linux/drivers/mmc/core/sdio_uart.c

## Purpose
`sdio_uart.c` is an SDIO function driver that exposes SDIO UART/GPS functions as TTY devices (`ttySDIO*`). It implements a sleeping SDIO-access version of 16550-style serial behavior instead of using the normal 8250 path.

## Important APIs/data structures
Central state is `struct sdio_uart_port`, containing `tty_port`, `sdio_func`, locks, FIFO, UART counters, clock/control state, and register offset. It registers `sdio_uart_driver` with SDIO IDs for UART and GPS classes, and `sdio_uart_tty_driver` with TTY operations. Important functions include probe/remove, port add/remove/get/put, activate/shutdown, IRQ handler, transmit/receive, termios updates, modem control, and proc output.

## Control flow
Module init allocates/registers a TTY driver, then registers the SDIO driver. Probe allocates a port, parses GPS tuple 0x91 for register offset and clock when needed, initializes the TTY port, assigns an index, and registers the device. Opening a TTY enables the SDIO function, claims IRQ, initializes UART registers, sets speed/control lines, and kicks the IRQ path. IRQ handling reads UART IIR/LSR/MSR, receives characters into the TTY flip buffer, handles modem changes, and drains the transmit FIFO.

## Dependencies
It depends on SDIO function APIs (`sdio_claim_host`, `sdio_enable_func`, `sdio_claim_irq`, byte I/O), TTY core, kfifo, serial register definitions, mutex/spinlock primitives, and SDIO CIS tuples for GPS-class setup.

## Integration points
The driver binds through the SDIO bus created by `sdio_bus.c`. It consumes SDIO I/O and IRQ APIs from the core and exposes character devices through the TTY subsystem.

## Risks
SDIO accesses can sleep, so locking differs from normal UART drivers. Lock ordering in removal is explicitly critical to prevent TTY users from accessing a disappearing function. IRQ recursion is guarded by `in_sdio_uart_irq`. The listed source contains a duplicated `port->icount.dcd);` line in proc output that appears syntactically invalid and should be treated as a build-risk signal. UART-class devices return `-ENOSYS` because basic setup is not implemented.

## Test/build signals
Build the module/object with SDIO and TTY enabled. Runtime signals include `ttySDIO*` creation for GPS-class devices, open/close behavior, RX/TX data transfer, modem-control ioctls, suspend/remove while open, IRQ claim/release, and clean module unload.
