# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_sriov.h

## Purpose

`bnx2x_sriov.h` is the shared SR-IOV declaration layer for bnx2x. It defines PF-side VF database objects, per-VF resource/state structures, mailbox and bulletin storage helpers, queue/filter data types, ID translation helpers, public SR-IOV/VF APIs, and no-op fallback implementations when `CONFIG_BNX2X_SRIOV` is disabled.

## Important APIs/Data Structures

- `enum sample_bulletin_result` describes PF-to-VF bulletin sampling results: unchanged, updated, or CRC error.
- `struct bnx2x_sriov` stores PCI SR-IOV capability data and the first absolute VF number owned by a PF.
- `struct bnx2x_vf_queue` stores the per-VF queue context pointer, VLAN/MAC/mcast-related slowpath objects, queue slowpath object, CID/index/SB fields, and whether leading-queue slowpath objects are initialized.
- `struct bnx2x_virtf` is the central per-VF object. It tracks config flags, link policy, state (`VF_FREE`, `VF_ACQUIRED`, `VF_ENABLED`, `VF_RESET`, `VF_LOST`), FLR/malicious/spoof flags, DMA mappings for stats and bulletin, allocated resources, IGU information, queue array pointer, BDF/BARs, filter state, leading RSS client, multicast/RSS objects, operation mutex, fastpath HSI version, and MAC/VLAN credit pools.
- `struct bnx2x_vf_mbx_msg`, `struct bnx2x_vf_mbx`, and `struct bnx2x_vf_sp` define PF-owned mailbox buffers and per-VF slowpath ramrod DMA areas.
- `struct bnx2x_vfdb` holds all VF objects, queue arrays, context DMA pages, SR-IOV info, mailbox/bulletin/SP DMA pools, FLR bitmaps, status-block pool counts, event synchronization, and bulletin synchronization.
- Macros such as `BP_VFDB()`, `BP_VF()`, `bnx2x_vfq()`, `for_each_vf()`, `for_each_vfq()`, `HW_VF_HANDLE()`, `FW_VF_HANDLE()`, and `vfq_stat_id()` centralize VF indexing and ID conversion.

## Control Flow

The header itself has no executable control flow beyond inline helpers, but it shapes the SR-IOV flow implemented by `bnx2x_sriov.c` and `bnx2x_vfpf.c`. PF initialization fills `bnx2x_vfdb`, assigns each `bnx2x_virtf`, and attaches slices of the shared `vfqs` array. VF acquire/init/setup paths update `bnx2x_virtf` state and queue objects. Mailbox paths use `bnx2x_vf_mbx` to copy guest TLVs into PF DMA memory and send responses. Bulletin paths use `BP_VF_BULLETIN()` to maintain PF-local bulletin content before DMAing it to a VF.

The `#ifdef CONFIG_BNX2X_SRIOV` section declares the real APIs. The `#else` section replaces them with inert inline functions and constants so non-SR-IOV builds can compile callers without pulling in PF/VF behavior.

## Dependencies

This header includes `bnx2x_vfpf.h` for channel TLVs and PF/VF protocol structures, and `bnx2x.h` for the core driver type definitions. It depends on Linux PCI SR-IOV constants, Ethernet address sizes, DMA address types, mutexes, queue slowpath object types, RSS/mcast/VLAN-MAC object types, and bnx2x firmware/HW constants exposed by other bnx2x headers.

## Integration Points

- `bnx2x_sriov.c` implements the PF-side lifecycle, resource, stats, bulletin, link, FLR, and admin APIs declared here.
- `bnx2x_vfpf.c` implements VF-side TLV sends and PF-side mailbox request dispatch using the mailbox, VF, queue, and filter structures from this header.
- `bnx2x_stats.c` includes this header for `bnx2x_iov_adjust_stats_req()` and VF/PF build stubs.
- Core bnx2x load, unload, interrupt, event ring, netdev, and PCI SR-IOV code can include this header without knowing whether SR-IOV is compiled in.

## Risks

- Many macros directly index arrays and assume `bp->vfdb` and queue arrays are valid; callers must perform SR-IOV and state checks first.
- ID conversion helpers encode assumptions about maximum VFs per path, PF handles, and CID layout. A mismatch with firmware or hardware layout would break event/stat routing.
- The fallback stubs often return success, which is correct for non-SR-IOV builds but can hide accidental call paths if build-time configuration is misunderstood.
- `struct bnx2x_virtf` owns synchronization-sensitive fields (`state`, `op_current`, `filter_state`, bulletin/stats mappings) that are touched by mailbox, FLR, admin, and stats paths.

## Test/Build Signals

- A successful `CONFIG_BNX2X_SRIOV=y` build validates that all declared objects and prototypes match their implementations.
- A successful non-SR-IOV build validates that all callers tolerate the stubbed no-op API.
- Runtime signals include correct VF count discovery, mailbox allocation alignment via `MBX_MSG_ALIGNED_SIZE`, correct VF queue/status-block assignment, and correct stats query IDs from `vfq_stat_id()`.
