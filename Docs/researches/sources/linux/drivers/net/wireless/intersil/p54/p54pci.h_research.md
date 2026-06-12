# Research: sources/linux/drivers/net/wireless/intersil/p54/p54pci.h

## Purpose
This header defines PCI/CardBus register bits, memory-mapped CSR layout, DMA ring descriptors, ring-control layout, register access macros, and private PCI state for the p54 PCI front end.

## Important APIs/data structures
Important constants include device interrupt bits (`ISL38XX_DEV_INT_*`), interrupt identify/ack/enable bits (`ISL38XX_INT_IDENT_*`), and control/status bits (`ISL38XX_CTRL_STAT_*`). Structures include `struct p54p_csr`, `struct p54p_desc`, `struct p54p_ring_control`, and `struct p54p_priv`. `P54P_READ()` and `P54P_WRITE()` wrap raw MMIO accesses.

## Control flow
The header has no executable flow. `p54pci.c` uses the CSR layout to reset/boot the device and uses ring-control descriptors to exchange RX/TX buffers with firmware.

## Dependencies
The header depends on Linux interrupt declarations, endian types, p54 common structures, PCI source inclusion, and the USB guard `P54USB_H` because some register defines are shared with USB backend code.

## Integration points
The PCI front end embeds `struct p54_common` first in `struct p54p_priv` and stores PCI resources, MMIO base, firmware handle, tasklet, DMA rings, SKB arrays, and completions needed by common callbacks.

## Risks
`struct p54p_csr` maps hardware registers directly, so offsets and padding are ABI-critical. Raw MMIO access macros bypass additional checks and require callers to handle endianness and ordering. Descriptor counts must match firmware expectations and the arrays used in `p54pci.c`.

## Test/build signals
Build signals are successful compilation of `p54pci.c` with this header. Runtime signals include correct firmware boot, interrupt acknowledgement, ring index movement, and absence of DMA descriptor corruption.
