# Research: sources/linux/drivers/irqchip/irq-mvebu-odmi.c

## Purpose
This driver implements the Marvell ODMI MSI parent controller. Each ODMI frame exposes eight MSI interrupts, allocated from a global bitmap and routed to parent GIC SPIs.

## Important APIs/Data Structures
`struct odmi_data` stores one frame's resource, base, and SPI base. Global `odmis`, `odmis_bm`, and `odmis_count` track all frames. `odmi_irq_chip` delegates parent mask/unmask/eoi/affinity and composes MSI writes to the frame's ODMIN_SET register.

## Control Flow
`mvebu_odmi_init()` reads `marvell,odmi-frames`, allocates frame state and bitmap, maps each frame resource, reads per-frame `marvell,spi-base`, and creates a generic MSI parent domain. Allocation finds a free hwirq, chooses the frame and local ODMI slot, allocates the corresponding parent GIC SPI as edge-rising, explicitly sets the parent IRQ type to edge-rising, and assigns chip data. Freeing releases the parent and clears the bitmap.

## Dependencies
It depends on OF irqchip initialization, parent GIC irqdomain, MSI parent-domain creation, `irq-msi-lib`, MMIO resource mapping, and spinlock-protected bitmap allocation.

## Integration Points
Registered as `IRQCHIP_DECLARE(mvebu_odmi, "marvell,odmi-controller", mvebu_odmi_init)`. Platform MSI users discover it through `DOMAIN_BUS_GENERIC_MSI` and `MATCH_PLATFORM_MSI`.

## Risks
The allocation failure path clears `odmis_bm` using `odmin` rather than the global `hwirq`, which could free the wrong bit for frames beyond zero. Global state assumes one ODMI controller set. Only eight interrupts per frame are supported because group events are intentionally unsupported.

## Test/Build Signals
Signals include correct frame resource mapping, SPI-base indexing, MSI compose data using `odmin << 12`, allocation/free across multiple frames, and parent edge-rising configuration.
