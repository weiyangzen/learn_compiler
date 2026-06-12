# Research: sources/linux/drivers/net/ethernet/tehuti/tn40_regs.h

## Purpose

This header defines the TN40xx MMIO register map and bit masks used by the `tn40xx` driver. It covers FIFO descriptor registers, interrupt status/mask registers, MAC and VLAN filter registers, MDIO registers, reset/control registers, FIFO configuration fields, interrupt cause bits, receive filter bits, frame-size masks, and clock/PLL status bits.

## Important APIs/Data Structures

- `TN40_REGS_SIZE` defines the BAR mapping size used by `tn40_probe()`.
- FIFO register offsets are grouped for TXD, RXF, RXD, and TXF configuration, write-pointer, and read-pointer registers.
- Interrupt registers include `TN40_REG_ISR`, `TN40_REG_IMR`, coalescing registers `TN40_REG_RDINTCM0`, `TN40_REG_RDINTCM2`, `TN40_REG_TDINTCM0`, and status/mask constants such as `TN40_IR_RX_DESC_0`, `TN40_IR_TX_FREE_0`, and `TN40_IR_LNKCHG0`.
- MAC/filtering registers include link status, unicast MAC registers, VLAN table base, max frame register, multicast exact/hash filters, and VPC/VIC/VGLB VLAN controls.
- MDIO registers include `TN40_REG_MDIO_CMD_STAT`, `TN40_REG_MDIO_CMD`, `TN40_REG_MDIO_DATA`, and `TN40_REG_MDIO_ADDR`; `TN40_GET_MDIO_BUSY()` and `TN40_GET_MDIO_RD_ERR()` decode command status.
- Control/reset constants include `TN40_REG_CTRLST_*`, `TN40_REG_RST_PORT`, `TN40_REG_DIS_PORT`, `TN40_REG_RST_QU`, `TN40_REG_DIS_QU`, and clock PLL flags.

## Control Flow

- Probe maps `TN40_REGS_SIZE` bytes from PCI BAR0 and later all register access is done relative to `priv->regs`.
- Ring setup uses FIFO configuration, read-pointer, and write-pointer offsets to bind DMA-coherent descriptor memory to hardware queues.
- Interrupt paths read `TN40_REG_ISR`, mask with the driver's `priv->isr_mask`, acknowledge causes, and write `TN40_REG_IMR` to enable or disable interrupt delivery.
- MDIO operations in `tn40_mdio.c` poll and program the MDIO command/status/data/address offsets.
- MAC setup and multicast/VLAN filtering in `tn40.c` program unicast MAC, filter, VLAN, max-frame, and control/status registers.
- Reset/start/stop paths use clock PLL and reset/disable registers to bring the port and queues into the expected state.

## Dependencies

- Uses kernel bitfield helpers such as `FIELD_GET()` and `GENMASK()` through including C files.
- Consumed by `tn40.h`, `tn40.c`, and `tn40_mdio.c`.
- Register semantics are tied to TN40xx hardware and firmware expectations; this header does not contain runtime validation.

## Integration Points

- PCI/MMIO integration is through `TN40_REGS_SIZE` and raw register offsets.
- NAPI/interrupt integration is through interrupt cause bits and coalescing register definitions.
- Phylink integration uses MAC link status and control bits indirectly through `tn40_set_link_speed()` and link-change handling.
- MDIO/PHY integration is through the MDIO register block and decoded busy/error bits.
- Netdev feature integration is through VLAN, multicast, promiscuous, max-frame, checksum, and descriptor field definitions used by the data path.

## Risks

- Register constants are duplicated conceptually with the legacy `tehuti.h` register map but use newer TN40 names. Cross-copying changes between them can introduce mismatches.
- `TN40_REG_CTRLST_BASE` references `REG_CTRLST_PRM_ENA` in the provided source, while the local prefix for the corresponding constant is `TN40_REG_CTRLST_PRM_ENA`; this is a compile-time risk if the macro is used.
- Raw offsets have no type safety. A wrong constant can write to an unrelated hardware block.
- Interrupt bit naming must match the hardware ISR layout exactly; missed bits can leave interrupts unacknowledged or disabled.
- MDIO status decoding depends on correct bit positions for busy and read-error flags.

## Test/Build Signals

- Build signal: all macros referenced by `tn40.c` and `tn40_mdio.c` must resolve during `CONFIG_TEHUTI_TN40` builds.
- Probe signal: successful BAR mapping and hardware reset imply `TN40_REGS_SIZE`, reset registers, and clock/PLL bits are usable.
- Runtime signal: link changes, Tx/Rx interrupts, MDIO reads/writes, VLAN filtering, multicast filtering, and MTU programming exercise distinct register groups from this header.
- Failure signal: timeouts in MDIO or hardware reset paths often point to incorrect register offsets, missing firmware, or nonresponsive hardware.
