# Research: sources/linux/drivers/media/pci/mantis/mantis_reg.h

## Purpose
`mantis_reg.h` is the register map and bitfield contract for the Mantis PCI bridge hardware.

## Important APIs/Data Structures
It defines offsets for DMA, RISC, interrupt, GPIF, I2C, UART, and control registers plus bit masks such as interrupt causes, DMA enables, GPIF flags, and I2C control bits. It does not expose functions.

## Control Flow
All executable Mantis source files use these constants when programming hardware. Probe maps BAR0, then subsystems read/write these offsets through `mmread/mmwrite`; IRQ handling acknowledges bits defined here; DMA and I2C use the same map for transfer control.

## Dependencies
It is a local hardware header with no major external dependencies, but it is consumed through `mantis_common.h` by most driver files.

## Integration Points
The header is the common integration layer between the hardware data sheet and PCI, DMA, DVB, I2C, UART, IOC, HIF, and event code.

## Risks
A wrong offset or mask affects runtime behavior globally and may cause hangs, missed interrupts, or invalid bus transactions. Register definitions are not type-checked.

## Test/Build Signals
Build only checks symbol presence. Runtime validation includes successful PCI initialization, working I2C/frontend attach, DMA transport, UART RC input, and CAM/HIF access.
