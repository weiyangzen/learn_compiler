# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/fs_enet.h

## Purpose
Defines the shared interfaces, state, descriptor helpers, packet sizing, and backend operation contract for the `fs_enet` driver.

## Important APIs/data structures
`struct fs_ops` is the hardware abstraction layer for setup, descriptor allocation, multicast programming, restart/stop, NAPI event masks, interrupt events, register dumps, and Tx restart. `struct fs_platform_info` stores CPM command, DPRAM offset, ring sizing, copybreak, and NAPI weight. `struct fs_enet_private` stores netdev-private state, locks, ring pointers, SKB arrays, phylink, event masks, and per-backend union state for FEC/FCC/SCC.

## Control flow
No major executable logic exists, but buffer descriptor access macros (`CBDW_*`, `CBDR_*`, `CBDS_*`, `CBDC_*`) provide the low-level read/modify/write operations used by the common Tx/Rx path and backends.

## Dependencies
Depends on Linux netdevice, PHY/phylink, DMA mapping, clock headers, and platform-specific CPM/FEC headers selected by configuration.

## Integration points
Included by all fs_enet source files. Backend source files define the extern `fs_fec_ops`, `fs_fcc_ops`, and `fs_scc_ops` declared here. `fs_enet-main.c` uses the structures and descriptor macros as its common ABI.

## Risks
The header contains platform-specific conditional layouts, including MPC5121 FEC register differences. The duplicate `cur_rx` member in `struct fs_enet_private` is notable and can confuse maintenance. Descriptor endian macros differ by CPM1 vs others.

## Test/build signals
Build signal is successful compilation across selected CPM/FEC configurations. Runtime signal is correct descriptor ring access and backend-private union use without layout mismatches.
