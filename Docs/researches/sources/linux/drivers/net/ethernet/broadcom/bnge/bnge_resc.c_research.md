# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_resc.c

## Purpose
`bnge_resc.c` computes and reserves BNGE hardware resources for the netdev and auxiliary/RoCE users. It sizes RX/TX/NQ/completion/stat/VNIC/RSS resources, negotiates reservations with firmware, allocates MSI-X vectors, initializes default ring configuration, and maintains the default RSS indirection table.

## Important APIs/Data Structures
- `bnge_reserve_rings()` builds a desired `struct bnge_hw_rings`, sends reservation through HWRM, reconciles firmware-granted resources, and updates `bd->rx_nr_rings`, `bd->tx_nr_rings`, and `bd->nq_nr_rings`.
- `bnge_fix_rings_count()` and `bnge_adjust_rings()` reduce RX/TX counts to fit completion/NQ limits and shared-channel mode.
- `bnge_alloc_irqs()` and `bnge_free_irqs()` allocate/free MSI-X vectors and resize rings based on available IRQs.
- `bnge_net_init_dflt_config()` allocates RSS indirection storage and initializes default rings; `bnge_net_uninit_dflt_config()` frees it.
- `bnge_aux_init_dflt_config()`, `bnge_aux_get_msix()`, and `bnge_aux_has_enough_resources()` manage auxiliary/RoCE resource shares.
- `bnge_get_rxfh_indir_size()` and `bnge_cal_nr_rss_ctxs()` calculate RSS context/table sizes.

## Control Flow
Default config allocation creates the RSS table and calls default ring initialization in shared-channel mode. Ring initialization queries maximum/default resources, trims shared rings so each NQ has RX/TX, reserves resources through firmware, and retries if firmware reduced counts. IRQ allocation asks PCI for MSI-X vectors within min/max bounds, stores vectors, then readjusts RX/TX/NQ counts to fit available vectors after auxiliary reservations. At open time, `bnge_reserve_rings()` is called again if current firmware reservations do not match current ring demand.

## Dependencies
- Depends on `bnge.h` for device-wide flags, ring counts, traffic class count, auxiliary/RoCE state, and firmware resource state.
- Depends on `bnge_hwrm_lib.h` for `bnge_hwrm_reserve_rings()`.
- Depends on `bnge_netdev.h` and `bnge_rmem.h` for RSS sizing and ring/page helpers.
- Uses Linux PCI MSI-X APIs, CPU count/RSS defaults, ethtool RSS default indirection helper, and device logging.

## Integration Points
- Called before netdev allocation/open to establish feasible ring and IRQ counts.
- `bnge_netdev.c` relies on the resulting `bd->rx_nr_rings`, `bd->tx_nr_rings`, `bd->nq_nr_rings`, and RSS table to allocate rings and configure queues.
- `bnge_hwrm_lib.c` provides firmware reservation and qcfg/qcaps data used here.
- Auxiliary/RoCE integration reserves MSI-X and stat contexts ahead of L2 netdev allocation when appropriate.
- RSS table values are later consumed by `bnge_fill_hw_rss_tbl()` and HWRM RSS config.

## Risks
- Ring-count math must account for shared versus separate channels, traffic classes, aggregate RX rings, completion rings, stat contexts, IRQ vectors, and auxiliary reservations; mistakes lead to invalid indexing or failed firmware allocation.
- `bnge_get_avail_msix()` subtracts current NQ demand from max IRQs; underflow is guarded by `num <= 0`, but changes to signed/unsigned types could reintroduce bugs.
- Firmware may grant fewer resources than requested; all dependent counts and RSS tables must be recalculated after reservation.
- RoCE minimum reservations intentionally reduce L2 resources; incorrect gating can starve either netdev or auxiliary functions.

## Test/Build Signals
- Build verifies PCI MSI-X and netdev RSS helper API compatibility.
- Runtime tests should include systems with low MSI-X counts, shared-channel mode, aggregate RX enabled, RoCE enabled/disabled, and multi-port devices.
- Open should fail cleanly with `-ENOMEM` when rings cannot be made nonzero.
- Regression signals include queue count mismatch, MSI-X allocation failure, RSS indirection size mismatch, and warnings about reduced RX rings or failed reservations.
