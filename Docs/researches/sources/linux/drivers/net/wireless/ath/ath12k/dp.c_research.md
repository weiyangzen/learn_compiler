# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp.c

## Purpose

`dp.c` implements the common ath12k datapath setup, teardown, peer datapath initialization, SRNG allocation, link descriptor provisioning, TX bank profile management, cookie-converter descriptor tables, pdev datapath allocation, and hardware-group assignment. It is the common datapath resource manager that ties HAL rings, WMI peer routing, RX/TX descriptors, and per-pdev state together.

## Important APIs/Data Structures

- Peer APIs: `ath12k_dp_peer_setup()` configures default REO routing and all RX TID queues; `ath12k_dp_peer_cleanup()` tears down primary-link RX TID state.
- Ring APIs: `ath12k_dp_srng_setup()` allocates DMA memory and initializes a HAL SRNG; `ath12k_dp_srng_cleanup()` releases it.
- Link descriptor APIs: `ath12k_dp_link_desc_setup()` allocates link descriptor banks and populates either an SRNG or scatter idle list; `ath12k_dp_link_desc_cleanup()` releases banks, rings, and scatter buffers.
- Pdev APIs: `ath12k_dp_pdev_pre_alloc()`, `ath12k_dp_pdev_alloc()`, and `ath12k_dp_pdev_free()` initialize per-radio datapath state and publish `dp_pdevs` with RCU.
- Vdev TX API: `ath12k_dp_vdev_tx_attach()` builds TCL metadata, configures vdev search policy, and assigns a TX bank profile.
- Cookie converter APIs: `ath12k_dp_get_rx_desc()` and `ath12k_dp_get_tx_desc()` map firmware cookies back to host descriptor objects.
- Device APIs: `ath12k_dp_cmn_device_init()` and `ath12k_dp_cmn_device_deinit()` wrap full common datapath setup/cleanup.
- Group APIs: `ath12k_dp_cmn_hw_group_assign()` and `ath12k_dp_cmn_hw_group_unassign()` wire a device datapath into `ath12k_hw_group`.

## Control Flow

The main initialization path is `ath12k_dp_cmn_device_init()` to `ath12k_dp_setup()`. Setup initializes locks and lists, creates the link-peer rhashtable, configures the WBM idle ring, provisions link descriptors, initializes cookie-converter SPT/PPT pages, initializes TX bank profiles, creates common SRNGs, optionally allocates REO queue LUTs, allocates TX completion status arrays, programs DSCP-to-TID mapping, and then calls RX allocation. Each failure label unwinds the completed subset in reverse order.

Peer setup first sends `WMI_PEER_SET_DEFAULT_ROUTING` with hash routing and a REO destination derived from the pdev MAC id. It then sets up RX TID queues for TIDs 0 through `IEEE80211_NUM_TIDS` and creates RX defrag context. On failure it looks up the peer under `dp->dp_lock` and deletes already-created TIDs through the architecture ops wrapper.

SRNG setup allocates aligned coherent DMA memory, derives MSI group assignment from hardware ring masks, sets interrupt thresholds by ring type, and calls `ath12k_hal_srng_setup()`. Common setup creates WBM release, TX TCL data/completion, REO reinject, RX release, REO exception, REO command/status rings, initializes the REO command ring, and programs REO hash routing.

Cleanup flows through `ath12k_dp_cleanup()`: destroy peer rhashtable, free link descriptors, clean cookie-converter descriptors and SKBs, free REO LUTs and bank profiles, release common SRNGs, clean REO command lists, free TX status buffers, and free RX resources.

## Dependencies

- Includes `core.h`, `dp_tx.h`, `hif.h`, `hal.h`, `debug.h`, `peer.h`, and `dp_cmn.h`.
- Calls into WMI for peer routing, HAL for SRNG/link descriptor/REO/TX-bank programming, HIF for MSI and CMEM writes, RX datapath helpers for RX TID/fragment/pdev allocation, and peer helpers for rhashtable and map lookup.
- Uses kernel DMA coherent allocation, spinlocks, mutexes, RCU pointer publication, completions, waitqueues, and SKB cleanup.

## Integration Points

- `dp.h` declares the public structures and prototypes implemented here.
- `dp_cmn.h` declares the common device/group and peer APIs implemented here for shared ath12k code.
- `dp_htt.c` uses `ath12k_ab_to_dp()`, `ath12k_dp_to_pdev_dp()`, and peer lookup helpers to update HTT-derived stats.
- `debugfs_sta.c` uses common datapath peer reset and lookup state guarded by `dp->dp_lock`.
- Hardware-specific datapath behavior is delegated through `struct ath12k_dp_arch_ops` wrappers defined in `dp.h`.

## Risks

- The setup function has many resource stages; a missed unwind leaves DMA memory, rings, or descriptor arrays allocated. There is an in-code FIXME noting TX status allocation is not fully freed on one error path.
- Cookie conversion relies on exact SPT page alignment, PPT indexes, and device-specific RX PPT base calculation. Bad cookies return NULL, but incorrect bounds can break RX/TX completion handling.
- RCU publication of `dp_pdevs` requires readers to hold RCU and teardown to call `synchronize_rcu()`.
- TX bank profile reference counting only decrements users; stale configuration reuse depends on the configured/users logic staying coherent.
- MSI group calculation depends on ring masks and target ring numbering, which vary by hardware parameters.

## Test/Build Signals

- Build must resolve many cross-file datapath symbols, HAL ring constants, hardware params, and architecture ops.
- Runtime setup logs warnings on failed ring setup, link descriptor setup, cookie converter setup, bank profile setup, REO LUT setup, RX allocation, and per-pdev RX/monitor allocation.
- Functional smoke signals include successful datapath device init/deinit, peer association/disassociation without leaked TID queues, valid RX/TX descriptor cookie lookup, TX bank assignment for vdevs, and no warnings from `ath12k_dp_srng_setup()` or HTT/RX setup paths.
