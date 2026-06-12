# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_hwrm_lib.h

## Purpose
`bnge_hwrm_lib.h` declares the higher-level HWRM helper API exported by `bnge_hwrm_lib.c`. It gives the rest of the BNGE driver typed entry points for firmware versioning, function/resource capabilities, backing store, rings, VNICs, filters, RSS, link, TPA, and statistics without exposing request-building details.

## Important APIs/Data Structures
- Defines convenience aliases for HWRM enable/flag bits such as `BNGE_PLC_EN_JUMBO_THRES_VALID`, `BNGE_PLC_EN_HDS_THRES_VALID`, and `BNGE_VNIC_CFG_ROCE_DUAL_MODE`.
- Declares lifecycle/capability functions: version get, function reset, set time, driver register/unregister, qcaps/qcfg, resource qcaps, VNIC qcaps, queue port config.
- Declares backing-store and ring APIs: `bnge_hwrm_func_backing_store()`, `bnge_hwrm_reserve_rings()`, `hwrm_ring_alloc_send_msg()`, and `hwrm_ring_free_send_msg()`.
- Declares VNIC/filter/RSS APIs for HDS, RSS context allocation, RSS config, VNIC config/allocation/free, L2 filter allocation/free, and RX mask updates.
- Declares link/stat APIs: PHY qcaps, link setting, pause setting, shutdown link, link update, stats context allocation/free, async event completion ring, TPA, and qstats.

## Control Flow
This header has no runtime control flow. It shapes inter-file call flow by making firmware helpers available to netdev, link, resource, and context-memory modules. Callers generally create high-level sequencing while implementation functions perform request allocation and HWRM send/drop internally.

## Dependencies
- Requires `struct bnge_dev`, `struct bnge_net`, `struct bnge_ctx_mem_type`, `struct bnge_hw_rings`, `struct bnge_vnic_info`, `struct bnge_l2_filter`, and `struct bnge_stats_mem` from BNGE headers.
- Uses HSI types such as `struct hwrm_nvm_get_dev_info_output` and HWRM flag constants.
- Depends on `bnge_hwrm.h` indirectly through implementation but not directly included here.

## Integration Points
- Included by `bnge_netdev.c` for open/close, ring/VNIC/filter/stats, and TPA setup.
- Included by `bnge_link.c` for PHY qcaps and link-update entry points.
- Included by `bnge_resc.c` for resource reservation and qcaps flows.
- Included by `bnge_rmem.c` for backing-store capability and configuration operations.

## Risks
- Prototype drift between this header and `bnge_hwrm_lib.c` breaks builds across multiple BNGE subsystems.
- The header exposes low-level ring allocation names with `hwrm_` prefixes; callers must pass correct BNGE ring types and completion IDs because the compiler cannot validate firmware semantics.
- Duplicate declaration of `bnge_hwrm_vnic_qcaps()` appears in the header; harmless for matching prototypes, but it is a maintenance signal.
- Adding new HWRM helpers without declaring them here can lead to local static workarounds or implicit dependency confusion.

## Test/Build Signals
- A full BNGE driver build verifies prototype consistency and visible type completeness.
- Open/close and probe paths exercise most declarations transitively.
- Link ethtool operations exercise the link-related declarations.
- Stats and RSS tests exercise qstats, stats context, VNIC RSS, and filter declarations through netdev operations.
