# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_type.h

## Purpose
`wx_type.h` is the shared hardware and software contract for Wangxun NIC drivers. It defines common register offsets, descriptor formats, queue/ring structures, PF/VF state, flags, statistics, and MMIO access helpers used by PF and VF code.

## important APIs/data structures
Important data structures include `struct wx` as the central adapter object, `struct wx_ring`, `struct wx_q_vector`, `struct wx_ring_feature`, `struct wx_mac_info`, `struct wx_mbx_info`, `struct vf_data_storage`, `struct vf_macvlans`, and descriptor unions `wx_tx_desc`/`wx_rx_desc`. Important enums include MAC/media types, feature indexes, adapter state bits, PF flags, flow control modes, and decoded packet type fields. Register macros cover global reset, GPIO, DMA, PSR filtering, VLAN/MAC switch tables, interrupts, descriptors, PTP, management mailbox, and VF/PF virtualization controls.

## control flow
The header itself contains only small inline helpers and macros. Control flow is established indirectly through state and callback fields inside `struct wx`, including `atr`, `configure_fdir`, `setup_tc`, `do_reset`, `ptp_setup_sdp`, and `set_num_queues`. MMIO helpers such as `rd32()`, `wr32()`, `rd32m()`, `wr32m()`, `rd64()`, `rd32ptp()`, and `wr32ptp()` are the primitive operations used by driver control paths.

## Dependencies
The header depends on kernel networking, PTP, bitfield, VLAN, phylink, DIM, and IP headers. It is consumed by nearly every listed C file and assumes kernel APIs for DMA mappings, netdevice state, descriptors, timers, workqueues, spinlocks, mutexes, seqlocks, and PCI MMIO.

## integration points
All listed libwx, ngbe, ngbevf, and txgbe files use `struct wx` and register definitions from this header. PF/VF SR-IOV code depends on `vf_data_storage`; interrupt code uses ISB and vector definitions; ethtool and queue setup use ring/count constants; hardware reset and link code use MAC/media fields.

## Risks
Because this header is a large shared contract, small definition changes have broad blast radius. The source snapshot includes duplicate definitions or fields, such as repeated `WX_PSR_VLAN_CTL_CFIEN`, repeated descriptor comments, and repeated `rsc_flush` in `struct wx`; these may be harmless compiler-wise in some cases but are maintenance hazards. Fixed array sizes such as 64 rings and 128 RSS/MTA entries must match device limits used by PF and VF paths.

## test/build signals
Any compile of `ngbe`, `ngbevf`, or `txgbe` exercises this header. Useful validation includes sparse/checkpatch for duplicate definitions, driver build warnings, and runtime smoke tests that cover MMIO access, queue allocation, interrupts, PTP, RSS, SR-IOV, and reset.
