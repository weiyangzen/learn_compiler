# Research: sources/linux/drivers/media/pci/netup_unidvb/netup_unidvb_spi.c

## Purpose
This file exposes the NetUP card's internal SPI controller as a Linux SPI host, primarily to access the onboard FPGA flash device. It registers a single-chip-select SPI controller and creates an `m25p128` SPI flash device with a read-only 16 MiB MTD partition.

## Important APIs/Data Structures
- `netup_spi_init()` allocates and registers the SPI controller and board device.
- `netup_spi_release()` unregisters the controller and masks/acknowledges SPI interrupts.
- `netup_spi_interrupt()` handles SPI completion IRQs and wakes waiters.
- `netup_spi_transfer()` is the `spi_controller.transfer_one_message` implementation.
- `struct netup_spi_regs` models the 1024-byte data window plus control/status and clock-divider registers.

## Control Flow
Initialization uses `devm_spi_alloc_host()`, fills controller capabilities, points registers at BAR0 offset `0x4000`, sets the clock divider, enables the NetUP SPI IRQ, registers the controller, then creates the flash child device. Transfers reset chip select, fragment each `spi_transfer` into 1024-byte chunks, copy TX data or zero-fill the MMIO buffer, start the hardware transaction with interrupt masking, and wait up to six seconds for `SPI_STATE_DONE`. The interrupt acknowledges the controller IRQ, disables its interrupt mask, marks the state done, and wakes the transfer.

## Dependencies
The file depends on Linux SPI controller APIs, SPI flash platform data, MTD partition definitions, MMIO helpers, and the NetUP core/header. It assumes the shared PCI ISR forwards `NETUP_UNIDVB_IRQ_SPI` to `netup_spi_interrupt()`.

## Integration Points
`netup_unidvb_core.c` initializes SPI only when `spi_enable` is set or old firmware is detected. The core stores the controller-private state in `ndev->spi`, which is also the pointer used by the shared IRQ handler. The generated SPI flash name includes PCI bus, slot, and function.

## Risks
The transfer path does not check the return value of `wait_event_timeout()` directly; it infers timeout from the state. Only one chip select is supported. The flash partition is marked ROM, so write/update workflows would need separate handling. Failure after controller registration must unregister cleanly to avoid a stale controller.

## Test/Build Signals
Build requires SPI core, flash platform definitions, and MTD headers. Runtime success is visible through SPI controller registration, creation of the `m25p128` child, and lack of transfer timeout debug messages during flash reads.
