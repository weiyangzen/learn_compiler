# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac.h

## Purpose
This header defines the Qualcomm EMAC core register map, bit fields, constants, statistics, IRQ state, and main adapter structure shared across the EMAC driver.

## Important APIs/Data Structures
- Register offset and bit macros cover DMA, interrupt status/mask, MAC control, descriptors, mailboxes, wrapper CSR, hardware version, SGMII v2 shared registers, and statistics ranges.
- `enum emac_clk_id` indexes the clock array used by `emac.c`.
- `struct emac_stats` mirrors RX/TX hardware counters and includes a spinlock for synchronized accumulation.
- `struct emac_irq` stores the platform IRQ and active mask.
- `struct emac_adapter` ties together `net_device`, MDIO/PHY, EMAC base/CSR MMIO, embedded `emac_sgmii`, stats, clocks, descriptor rings, flow-control settings, DMA tuning, work item, message mask, and reset mutex.
- Declared helpers include `emac_reinit_locked()`, `emac_reg_update32()`, `emac_set_ethtool_ops()`, and `emac_update_hw_stats()`.

## Control Flow
The header does not execute logic. It defines the shared state layout that lets probe initialize resources, MAC code program hardware registers, SGMII code access internal PHY state, ethtool/stat paths read counters, and reset work coordinate across subsystems.

## Dependencies
It includes Linux IRQ, netdevice, clock, and platform headers plus local `emac-mac.h`, `emac-phy.h`, and `emac-sgmii.h`. This makes it the central include for the EMAC implementation files.

## Integration Points
Every EMAC source file relies on this header for adapter and register definitions. `emac.c` owns allocation and lifecycle of `struct emac_adapter`; MAC, PHY, ethtool, and SGMII helpers consume the embedded fields and constants.

## Risks
Register macros must match hardware exactly; mistakes propagate through the whole driver. `struct emac_stats` ordering is used by `emac_update_hw_stats()` pointer iteration, so field reordering can corrupt statistics mapping. The broad include footprint can hide dependency cycles or make unrelated changes trigger rebuilds across the driver.

## Test/Build Signals
Compile-time coverage is strong because all EMAC units include this header. Runtime validation is indirect: correct interrupt bits, descriptor limits, MTU bounds, clock indices, and stats layout are exercised by probe, traffic, ethtool, and reset paths.
