# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/mac-scc.c

## Purpose
Implements the `fs_ops` backend for CPM SCC Ethernet controllers, programming SCC registers and parameter RAM for the common `fs_enet` netdev path.

## Important APIs/data structures
Exports `const struct fs_ops fs_scc_ops`. Uses `scc_t`, `scc_enet_t`, CPM command helpers, Muram descriptor memory, SCC event masks, and `fep->scc` private state for SCC registers, parameter RAM, and multicast hash state.

## Control flow
`setup_data()` initializes parameter data and event masks. `allocate_bd()` allocates descriptor rings from CPM MURAM and maps them into `ring_base`. `restart()` disables SCC, clears parameter RAM, writes descriptor base offsets, function-code registers, max buffer and frame sizes, CRC presets, address/hash tables, station address, descriptors, CPM init command, event masks, GSMR/PSMR mode fields, duplex bits, multicast state, and finally enables Rx/Tx. Stop waits briefly, masks SCC events, disables Rx/Tx, and cleans descriptors. NAPI helpers manage SCC event/mask registers.

## Dependencies
Depends on CPM/SCC definitions through `fs_enet.h`, MURAM allocation APIs, common descriptor helpers, and phylink-driven duplex information from `fs_enet-main.c`.

## Integration points
Selected by `fs_enet-main.c` for CPM1/CPM2 SCC compatible strings when `CONFIG_FS_ENET_HAS_SCC` is enabled. It shares common Tx/Rx rings and NAPI processing with other fs_enet backends.

## Risks
SCC setup is highly dependent on correct MURAM offsets and CPM command values. Stop loop checks the SCC mask value, which is a subtle timeout condition. The register dump length uses a pointer-size expression for parameter RAM, a maintenance hazard.

## Test/build signals
Runtime signals include successful MURAM allocation, CPM init/restart commands completing, SCC interrupts being acknowledged, and clean packet Tx/Rx through the common NAPI path.
