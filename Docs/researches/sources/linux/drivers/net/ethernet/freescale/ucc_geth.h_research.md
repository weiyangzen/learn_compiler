# Research: sources/linux/drivers/net/ethernet/freescale/ucc_geth.h

## Purpose
Defines the shared register layout, constants, firmware parameter blocks, statistics blocks, enums, configuration structures, private driver state, and cross-file prototypes for the QUICC Engine UCC Gigabit Ethernet driver.

## Important APIs/Data Structures
- `struct ucc_geth` maps the UCC Ethernet register block, including MAC configuration, station address, TBI, and hardware statistics registers.
- `struct ucc_geth_info` is the driver configuration contract used by probe/startup: UCC fast info, checksum/filtering options, FIFO sizes, frame limits, VLAN/QoS tables, statistics mode, thread counts, RISC allocation, clocks, and TBI node.
- `struct ucc_geth_private` is the runtime state shared by `ucc_geth.c` and `ucc_geth_ethtool.c`.
- Firmware-facing structures such as `ucc_geth_tx_global_pram`, `ucc_geth_rx_global_pram`, thread PRAM structures, scheduler state, BD queue tables, and firmware statistics structures describe QE MURAM layout.
- Macros define UCC event masks, Tx/Rx BD error bits, ring constraints, alignment requirements, default FIFO sizes, MACCFG/UPSMR bit fields, and TBI register values.

## Control Flow
The header has no executable flow, but its structures shape driver initialization. `ucc_geth.c` fills `struct ucc_geth_info`, allocates MURAM blocks matching the packed PRAM structures, programs register bits using the macros, and updates `struct ucc_geth_private` as rings and phylink state are created. `ucc_geth_ethtool.c` reads the same private state and statistics structures.

## Dependencies
Includes Linux kernel, list, phylink, Ethernet address, and Freescale QE/UCC/UCC-fast headers. It assumes big-endian MMIO register access and QE buffer-descriptor definitions from the included SoC headers.

## Integration Points
Included by `ucc_geth.c` and `ucc_geth_ethtool.c`. Exposes `uec_set_ethtool_ops()` and `init_flow_control_params()` across the two translation units, and anchors the netdev private layout used by phylink, ethtool, NAPI, PM, and QE command code.

## Risks
This copied header contains duplicated text/fragments, including a duplicated `UCC_GETH_UPSMR_INIT` definition and repeated comment text in RX firmware statistics. The many packed hardware structures are ABI-sensitive; any field order, alignment, or endian mistake breaks QE firmware interaction. Ring-size macros use power-of-two mask arithmetic, so configured ring lengths must stay powers of two where ring wrapping uses `size - 1`. Changes to `struct ucc_geth_private` affect several lifecycle stages at once.

## Test/Build Signals
Compiler type-checking across `ucc_geth.c` and `ucc_geth_ethtool.c` validates most declarations. Useful checks include duplicate macro warnings, structure-size assumptions for `sizeof(struct ucc_geth)`, successful ethtool statistics access, correct MURAM allocation sizes, and packet-ring behavior with the configured `TX_BD_RING_LEN` and `RX_BD_RING_LEN`.
