# Research: sources/linux/drivers/misc/ibmasm/uart.c

## Purpose
Optionally registers the IBM service processor's Scout COM B UART as a shared-IRQ 8250 serial port when the OS owns it.

## Important APIs/Data Structures
Public functions are `ibmasm_register_uart()` and `ibmasm_unregister_uart()`. It uses `struct uart_8250_port`, `sp->serial_line`, `sp->base_address`, and low-level UART interrupt helpers.

## Control Flow
Registration computes the UART MMIO base at `SCOUT_COM_B_BASE`, reads the scratch register, and skips registration if the value is zero, indicating service-processor ownership. Otherwise it initializes an 8250 port with the service-processor IRQ, 3.6864 MHz clock, shared IRQ flag, memory I/O type, and MMIO base. On successful `serial8250_register_8250_port()`, it enables UART interrupts. Unregister disables UART interrupts and unregisters the recorded serial line unless registration had been skipped or failed.

## Dependencies
Compiled only when `CONFIG_SERIAL_8250` is enabled by the Makefile and `ibmasm.h`. Depends on serial core, 8250 APIs, UART register definitions, and `lowlevel.h`.

## Integration Points
Called from `module.c` after service-processor setup and before removal teardown. Shares the same PCI IRQ as the service-processor interrupt path.

## Risks
Ownership detection relies solely on `UART_SCR`. Shared IRQ configuration must coexist with the IBM ASM interrupt handler. If registration fails, interrupts are not enabled and `sp->serial_line` remains negative.

## Test/Build Signals
Build signal is conditional inclusion with `CONFIG_SERIAL_8250`. Runtime signals include a dev_info message when SP owns the UART, a registered ttyS-style port when OS-owned, UART interrupts enabled only after successful registration, and clean unregister on device removal.
