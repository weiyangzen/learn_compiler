# Research: sources/linux/drivers/net/ethernet/broadcom/bcmsysport.h

## Purpose
This header defines the hardware contract and private driver data for the Broadcom SYSTEMPORT Ethernet MAC driver. It contains descriptor formats, register offsets, bit masks, statistics layouts, ring state, hardware-variant parameters, and MMIO helper generators used by `bcmsysport.c`.

## Important APIs/Data Structures
- Descriptor and status structures include `struct bcm_tsb`, `struct bcm_rsb`, and descriptor field masks such as `DESC_ADDR_HI_MASK`, `DESC_STATUS_MASK`, and `DESC_LEN_MASK`.
- Register blocks cover top control, L2 interrupts, RXCHK, TXCHK, RBUF, TBUF, UniMAC, GIB, RDMA, and TDMA.
- Statistics structures include `bcm_sysport_pkt_counters`, RX/TX counter groups, `bcm_sysport_mib`, `bcm_sysport_stats`, and `bcm_sysport_stats64`.
- Runtime objects include `bcm_sysport_cb`, `bcm_sysport_tx_ring`, and `bcm_sysport_priv`.
- `BCM_SYSPORT_IO_MACRO()` generates typed inline readers and writers for each MMIO block.
- `enum bcm_sysport_type` and `struct bcm_sysport_hw_params` distinguish full SYSTEMPORT from SYSTEMPORT Lite.

## Control Flow
The header has no runtime control flow by itself. Its macros and structures shape the control flow in `bcmsysport.c`: descriptor programming follows the field masks defined here, interrupt handling uses `INTRL2_*` masks, RX/TX setup follows RDMA and TDMA register definitions, and statistics walking depends on the declared counter layout matching hardware order.

## Dependencies
- Requires Linux networking and kernel integer types through the source files that include it.
- Includes `unimac.h` for UniMAC command, MIB, and MAC register definitions.
- Uses DSA size constants through `bcm_sysport_priv` queue mapping storage.

## Integration Points
- Provides the shared ABI between the C driver and SYSTEMPORT hardware register layout.
- Exposes private structures consumed by netdevice, NAPI, ethtool, power-management, and DSA handling in `bcmsysport.c`.
- Descriptor constants define how DMA memory allocated by the driver is interpreted by RDMA and TDMA hardware.

## Risks
- The statistics structures are documented as hardware-order sensitive; reordering fields or offsets would break ethtool counters.
- Several constants differ for SYSTEMPORT Lite, so shared helpers must correctly account for `is_lite`.
- Register aliases and overlapping offsets, such as RDMA counter/index reuse, require call sites to use the right symbolic name for context.
- Ring sizing and descriptor masks bound DMA operations; mismatches can produce memory corruption or dropped packets.

## Test/Build Signals
- Compile-time signals include successful inclusion from `bcmsysport.c` and the `BUILD_BUG_ON(sizeof(struct bcm_tsb) != 8)` check in the source file.
- Runtime validation comes indirectly from successful RX/TX DMA operation, correct ethtool stat names/values, working interrupt masks, and variant-specific SYSTEMPORT Lite probe behavior.
