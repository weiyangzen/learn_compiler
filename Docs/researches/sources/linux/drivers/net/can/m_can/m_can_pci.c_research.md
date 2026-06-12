# Research: sources/linux/drivers/net/can/m_can/m_can_pci.c

## Purpose
`m_can_pci.c` is the PCI glue for Intel PCI devices exposing Bosch M_CAN IP through MMIO. It provides register/FIFO access callbacks, PCI probe/remove, IRQ allocation, runtime PM setup, and delegates controller behavior to the common M_CAN class.

## Important APIs/data structures
`struct m_can_pci_priv` embeds `struct m_can_classdev` and stores the mapped BAR base. `m_can_pci_ops` implements `read_reg`, `write_reg`, `read_fifo`, and `write_fifo` using `readl`, `writel`, `ioread32`, and `iowrite32`. The PCI ID table matches Intel device IDs `0x4bc1` and `0x4bc2`, using `M_CAN_CLOCK_FREQ_EHL` as driver data.

## Control flow
Probe enables the PCI device through managed PCI helpers, sets bus mastering, maps BAR0, allocates an M_CAN class netdevice, stores the BAR base, allocates one IRQ vector, fills class fields including clock frequency, IRQ number, edge-triggered IRQ behavior, and MMIO ops, then registers the class. After registration it enables wrapper interrupt control at `CTL_CSR_INT_CTL_OFFSET` and allows runtime PM autosuspend. Removal forbids runtime PM, disables wrapper interrupt control, unregisters/frees the M_CAN class device, and releases IRQ vectors.

## Dependencies
This file depends on PCI, PM runtime, netdevice, and `m_can.h`. It assumes the PCI BAR contains both M_CAN registers and Message RAM at offsets compatible with the common class's register and FIFO offsets.

## Integration points
The common M_CAN class calls this file's ops for every register and Message RAM access. PCI device matching and module autoload are provided by `MODULE_DEVICE_TABLE(pci, ...)`. System suspend/resume delegates to `m_can_class_suspend()` and `m_can_class_resume()`.

## Risks
The driver marks interrupts as edge-triggered for the class, so the shared interrupt handler loops until the M_CAN IR register reaches zero; incorrect classification would risk missed or repeated interrupts. The wrapper interrupt control register is outside the common M_CAN IP and must be enabled after registration and disabled during remove. BAR layout assumptions are hardware-specific.

## Test/build signals
Build requires `CONFIG_PCI` and `CONFIG_CAN_M_CAN`. Runtime signals include successful BAR mapping, one IRQ vector, `m_can_class_register()` reporting a registered device, interrupts arriving after wrapper enable, and clean runtime/system PM transitions.
