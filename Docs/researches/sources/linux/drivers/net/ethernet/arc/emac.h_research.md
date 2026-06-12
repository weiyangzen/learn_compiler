# Research: sources/linux/drivers/net/ethernet/arc/emac.h

## Purpose
This header defines the ARC EMAC core register interface, descriptor format, private driver state, inline register accessors, and exported probe/remove declarations shared by ARC EMAC source files.

## Important APIs/Data Structures
Important macros cover interrupt/status bits (`TXINT_MASK`, `RXINT_MASK`, `ERR_MASK`, `MDIO_MASK`), control bits (`EN_MASK`, `TXRN_MASK`, `RXRN_MASK`, `PROM_MASK`), descriptor bits (`OWN_MASK`, `FIRST_MASK`, `LAST_MASK`, `LEN_MASK`), ring sizes, NAPI weight, and buffer size. Important structs are `arc_emac_bd`, `buffer_state`, `arc_emac_mdio_bus_data`, and `arc_emac_priv`. Inline APIs are `arc_reg_set`, `arc_reg_get`, `arc_reg_or`, and `arc_reg_clr`; exported declarations include `arc_mdio_probe`, `arc_mdio_remove`, `arc_emac_probe`, and `arc_emac_remove`.

## Control Flow
There is no standalone control flow. The register helpers perform direct MMIO reads and writes using register enum indices scaled by `sizeof(int)`. Descriptor ownership bits determine TX/RX flow in `emac_main.c`.

## Dependencies
The header depends on Linux device, DMA, netdevice, PHY, and clock APIs. It assumes a memory-mapped register block with the enum register ordering shown in the file.

## Integration Points
`emac_main.c` uses this header for all core driver state and register access. `emac_mdio.c` and platform glue use the MDIO bus data and probe/remove declarations.

## Risks
The descriptor `data` field is `dma_addr_t` but comments describe a 32-bit pointer; platforms with wider DMA addresses need correct DMA mask handling elsewhere. Register indices are positional, so enum reordering changes all MMIO offsets. Ring sizes and buffer size are fixed.

## Test/Build Signals
Build verifies all users share consistent struct definitions. Runtime signals include correct register access, DMA descriptor ownership transitions, successful MDIO probing, and stable TX/RX ring operation.
