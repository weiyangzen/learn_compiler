# Research: sources/linux/drivers/gpib/include/quancom_pci.h

## Purpose
This header provides Quancom PCI interrupt control/status register definitions for Quancom GPIB boards.

## Important APIs/data structures
`enum quancom_regs` defines `QUANCOM_IRQ_CONTROL_STATUS_REG` at offset `0xfc`. `enum quancom_irq_control_status_bits` defines readable asserted status and writable interrupt enable; comments indicate any write clears the interrupt.

## Control flow
There is no executable flow. Drivers read the status bit in interrupt context and write the enable bit to clear/re-enable interrupts.

## Dependencies
The header is standalone and include-guarded.

## Integration points
`ines.h` includes it, and `ines_gpib.c` uses the constants for `PCI_CHIP_QUANCOM` attach, interrupt acknowledge, and detach interrupt disable.

## Risks
The write-to-clear behavior means careless writes can acknowledge interrupts unexpectedly. The register offset is used relative to the GPIB I/O base in the INES path, so BAR/offset assumptions must match hardware.

## Test/build signals
Compile signal is INES with Quancom PCI support. Runtime signal is interrupts clearing and re-enabling correctly without lost FIFO/controller events.
