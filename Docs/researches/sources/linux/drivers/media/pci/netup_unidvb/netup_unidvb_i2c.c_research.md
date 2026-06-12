# Research: sources/linux/drivers/media/pci/netup_unidvb/netup_unidvb_i2c.c

## Purpose
This file implements the card's two internal I2C controllers as Linux `i2c_adapter` instances. It translates `i2c_msg` transfers into writes to NetUP TWI/FIFO MMIO registers and uses device interrupts plus a wait queue to advance multi-byte read/write transfers.

## Important APIs/Data Structures
- `netup_i2c_register()` and `netup_i2c_unregister()` create and remove both bus adapters.
- `netup_i2c_interrupt()` handles controller completion, address NACK, data NACK, RX FIFO, and TX FIFO events.
- `struct netup_i2c_regs` and `struct netup_i2c_fifo_regs` define the controller register layout.
- `netup_i2c_xfer()` is the `i2c_algorithm.master_xfer` implementation.
- Internal state values such as `STATE_WAIT`, `STATE_DONE`, `STATE_WANT_READ`, `STATE_WANT_WRITE`, and `STATE_ERROR` live in the shared NetUP header.

## Control Flow
Adapter init picks the BAR0 register block for bus 0 or 1, resets the controller, copies a template adapter, and calls `i2c_add_adapter()`. A transfer locks the bus state, resets if a previous transaction was incomplete, then starts each message by programming length, address, direction, and interrupt enables. The interrupt handler changes state and wakes waiters; the transfer loop refills or drains FIFOs until completion, error, or a one-second timeout.

## Dependencies
The file depends on Linux I2C core APIs, MMIO accessors, spinlocks, wait queues, and NetUP register/IRQ definitions from `netup_unidvb.h`. The core driver must enable the I2C IRQ bits in the global interrupt mask and route shared IRQs to `netup_i2c_interrupt()`.

## Integration Points
`netup_unidvb_core.c` registers both adapters before attaching demods, tuners, and LNB controllers. Frontend attachment code passes these adapters to `dvb_attach()` calls. The shared PCI ISR dispatches bus-specific interrupt bits to `ndev->i2c[0]` or `ndev->i2c[1]`.

## Risks
FIFO handling relies on hardware status fields and does not support advanced I2C flags beyond basic I2C/SMBus emulation. Timeout and NACK paths return generic errors, which can make frontend attach failures hard to distinguish. State is protected with a spinlock, but the transfer loop repeatedly unlocks while sleeping, so interrupt ordering is important.

## Test/Build Signals
Build success requires `CONFIG_I2C` and the NetUP header's state definitions. Runtime signals include "registered I2C bus" logs, successful frontend module probes over both adapters, and absence of transfer timeout or invalid-state debug messages.
