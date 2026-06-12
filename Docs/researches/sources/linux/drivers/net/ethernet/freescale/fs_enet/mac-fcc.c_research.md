# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/mac-fcc.c

## Purpose
Implements the `fs_ops` backend for CPM2 FCC Ethernet controllers, handling parameter RAM setup, descriptor allocation, multicast filtering, restart/stop, NAPI interrupt control, event handling, register dumps, and Tx recovery.

## Important APIs/data structures
Exports `const struct fs_ops fs_fcc_ops`. Uses `fcc_t`, `fcc_c_t`, `fcc_enet_t`, CPM command helpers, `fep->fcc` private state, and FCC event masks `FCC_NAPI_EVENT_MSK`, `FCC_EVENT`, and `FCC_ERR_EVENT_MSK`.

## Control flow
`setup_data()` performs FCC parameter-data setup and installs event masks. `allocate_bd()` uses coherent DMA memory for Rx/Tx descriptors. `restart()` disables the engine, clears parameter RAM, writes descriptor bases, buffer sizes, CRC settings, station address, multicast state, RMII/duplex settings, initializes descriptors, issues CPM init, clears/enables events, configures GFMR/FPSMR, and enables Rx/Tx. Stop clears enable bits, events, masks, and descriptors. NAPI helpers mask/unmask FCC events. `tx_restart()` scans descriptors backwards from hardware TBPTR and issues a CPM restart after toggling transmitter enable.

## Dependencies
Depends on CPM2/FCC register definitions from platform headers through `fs_enet.h`, Linux DMA APIs, netdev multicast APIs, and `fs_enet-main.c` for common rings and packet flow.

## Integration points
Selected by `fs_enet-main.c` for `fsl,cpm2-fcc-enet` when `CONFIG_FS_ENET_HAS_FCC` is enabled. MDIO may be provided by `mii-bitbang.c` for CPM2 bitbanged buses.

## Risks
FCC restart touches many register and parameter RAM fields; wrong DPRAM offsets or endian accessors break the device. `fen_gaddrl` restore appears to write `gaddrh`, which is a suspicious area. Tx restart intentionally retransmits possible ready descriptors.

## Test/build signals
Runtime signals include successful CPM init commands, FCC interrupts arriving, NAPI events clearing/re-enabling, packet Tx/Rx, and no Tx recovery warnings under error injection.
