# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_reg.h

## Purpose
- Defines the Samsung SXGBE MMIO register map and register bit/field encodings used by the SXGBE MAC, MDIO, MMC, timestamping, MTL, and DMA code.
- Provides capability extraction macros and interrupt masks shared by the SXGBE implementation files.

## Important APIs/Data Structures
- MAC register offsets cover TX/RX configuration, packet filtering, hash table, VLAN, flow control, RX queue control, interrupts, PMT, version/debug, and hardware feature registers.
- MDIO register offsets include simple and compound command/data paths, scan/alive/status registers, and the Clause 22 port selector.
- MMC register offsets define 64-bit low/high counter pairs for TX/RX bytes, packets, multicast/broadcast, CRC, length, pause, VLAN, FIFO overflow, and underflow stats.
- MTL register macros define global MTL registers, RX queue DMA maps, per-TX queue operation/ETS/debug registers, and per-RX queue operation/status registers.
- DMA register macros define global DMA mode/sysbus/status/debug registers, per-channel control, descriptor base/tail/ring-length/current-address, watchdog, status, and interrupt enable/status bits.
- Hardware feature macros extract capability fields from three hardware feature registers into driver feature booleans and counts.

## Control Flow
- This header has no runtime logic; it is included by driver implementation files that perform `readl()`/`writel()` using the defined offsets and bit masks.
- Main driver reset writes `SXGBE_DMA_SOFT_RESET` to `SXGBE_DMA_MODE_REG`.
- Main driver feature discovery reads `SXGBE_CORE_HW_FEA_REG(index)` and decodes fields with `SXGBE_HW_FEAT_*` macros.
- DMA and MTL helpers use the channel/queue register macros to program each queue by index.

## Dependencies
- Assumes kernel bit helpers such as `BIT()` are available through includers.
- Must stay synchronized with the SXGBE hardware specification and the companion MAC/DMA/MTL/descriptor implementations.
- Used by the listed `sxgbe_main.c`, `sxgbe_mdio.c`, `sxgbe_mtl.c`, and `sxgbe_platform.c` files and by unlisted SXGBE core/DMA helpers.

## Integration Points
- `sxgbe_main.c` uses speed, RX/TX enable, VLAN/filter, MMC, DMA reset, hardware feature, and interrupt masks.
- `sxgbe_mdio.c` uses MDIO command/address/data register offsets and Clause 22 selector.
- `sxgbe_mtl.c` uses MTL operation-mode and per-queue macros.
- Descriptor/DMA helper files outside this work item likely use the per-channel DMA and interrupt status macros.

## Risks
- Macro-only register maps provide no type checking or bounds checks for channel/queue/address indices; invalid indices compute invalid MMIO offsets.
- A typo in feature extraction or register offset can silently misconfigure capabilities, queue counts, stats, or interrupts.
- Some naming inconsistencies, such as `SXGBE_HW_FEAT_PMT_TEMOTE_WOP`, can make future maintenance error-prone.
- Register definitions are shared across multiple files, so changing a mask or offset can have broad runtime impact without localized compiler failures.

## Test/Build Signals
- Build catches missing macro names but not incorrect numeric values.
- Runtime validation includes successful reset completion, correct hardware feature logs, working MDIO operations, valid MMC stats, functional DMA interrupts, and queue-specific MTL/DMA behavior under traffic.
