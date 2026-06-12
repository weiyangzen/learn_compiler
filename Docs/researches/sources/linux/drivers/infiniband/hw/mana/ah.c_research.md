# Research: sources/linux/drivers/infiniband/hw/mana/ah.c

## Purpose
This file implements MANA address handle creation and destruction for RoCE address vectors used by kernel UD/GSI sends.

## Important APIs/data structures
- `mana_ib_create_ah()` validates a RoCE AH with GRH, allocates an AV from `mdev->av_pool`, and encodes MAC/IP/UDP/traffic fields into `struct mana_ib_av`.
- `mana_ib_destroy_ah()` frees the DMA-pool AV.
- `struct mana_ib_ah` stores the RDMA core AH, the AV pointer, and DMA address.

## Control flow
Creation rejects non-RoCE attributes, missing GRH, and userspace `udata`. It allocates a fixed-size AV buffer with `dma_pool_zalloc()`, reads the GRH, derives the network type, reverses MAC and GID byte order for hardware format, computes UDP source port from flow label, and handles IPv4-mapped IPv6 layout for IPv4 RoCE. Destruction unconditionally returns the AV to the DMA pool.

## Dependencies
The file depends on RDMA AH helpers, `rdma_gid_attr_network_type()`, `rdma_flow_label_to_udp_sport()`, `copy_in_reverse()` from `mana_ib.h`, and the DMA pool created in `device.c`.

## Integration points
`device.c` installs these functions as `.create_ah` and `.destroy_ah`. `wr.c` prepends the AH AV DMA address as the first SGE for UD sends.

## Risks
Userspace AH creation is deliberately unsupported. Byte-order reversal is hardware-specific and must stay consistent with QP modify path address formatting. Destroy assumes `create_ah()` succeeded and `ah->av` is valid.

## Test/build signals
Build requires `MANA_AV_BUFFER_SIZE` and `struct mana_ib_av` from `mana_ib.h`. Runtime signals are successful AH creation for GRH RoCE attributes and correct UD packets using the programmed destination MAC/IP and DSCP/hop-limit fields.
