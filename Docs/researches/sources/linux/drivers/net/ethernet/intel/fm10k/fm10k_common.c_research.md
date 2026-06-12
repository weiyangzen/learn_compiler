# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_common.c

## Purpose
`fm10k_common.c` implements generic hardware support shared by PF and VF paths: PCIe bus capability discovery, invariant initialization, Tx/Rx start/stop, queue disable, hardware statistic reads/updates, stat unbinding, and generic host-readiness checks.

## Important APIs and Data Structures
- Bus/invariant APIs: `fm10k_get_bus_info_generic()` and `fm10k_get_invariants_generic()`.
- Hardware lifecycle APIs: `fm10k_start_hw_generic()`, `fm10k_disable_queues_generic()`, and `fm10k_stop_hw_generic()`.
- Stats APIs: `fm10k_read_hw_stats_32b()`, internal 48-bit stats helpers, `fm10k_update_hw_stats_q()`, and `fm10k_unbind_hw_stats_q()`.
- Link/host state API: `fm10k_get_host_state_generic()`.
- Mutates `struct fm10k_hw`, especially `hw->bus`, `hw->bus_caps`, `hw->mac`, `hw->mbx`, and `struct fm10k_hw_stats_q`.

## Control Flow
Bus discovery reads PCIe capability/status/control words and maps width, speed, and payload fields into fm10k enums. Invariant setup initializes the GLORT map to none and records the bounded MSI-X vector count.

Starting hardware sets `mac.tx_ready`. Stopping calls queue disable for `max_queues`. Queue disable clears Tx/Rx enable bits for each queue, flushes, then polls until every queue reports disabled or a timeout returns `FM10K_ERR_REQUESTS_PENDING`.

Stats update reads owner IDs before and after counter sampling to avoid attributing stats to a queue whose owner changed mid-read. It accumulates counts only when the saved stats index matches the current valid ID, then advances hardware base counters. Host-state checking processes the mailbox, detects Tx disable/reset conditions, checks mailbox timeout/open state, requests logical-port mapping if absent, and reports readiness through `host_ready`.

## Dependencies
- Includes `fm10k_common.h`.
- Uses register access helpers, PCI config read helpers, fm10k register macros, error codes, mailbox operations, and hardware operation callbacks.
- Depends on hardware stats structures from `fm10k_type.h`.

## Integration Points
- PF/VF hardware operation tables can use these generic functions as common implementations.
- PCI probe/reset paths use bus information, invariant setup, start, and stop helpers.
- Periodic stats collection calls `fm10k_update_hw_stats_q()` and SR-IOV stats paths reuse the same queue stats representation.
- Link/service logic calls `fm10k_get_host_state_generic()` to decide whether the switch/host path is ready.

## Risks
- Queue disable polling must handle removed hardware; failing to check `FM10K_REMOVED()` could hang or report false errors.
- 48-bit counter reads depend on stable high-word sampling; changes can miscount wraparound.
- Owner-ID validation protects against queue reassignment races, but incorrect stat index handling can drop or double count stats.
- Host-ready logic couples mailbox state, Tx queue state, and DGLORT mapping; false readiness can expose a netdev before traffic can pass.

## Test and Build Signals
- Build with fm10k enabled validates generic symbol linkage.
- Runtime signals include correct PCIe bus reporting, successful queue shutdown during reset/remove, stable ethtool stats, no queue-disable timeout during normal reset, and link/host-ready transitions when the mailbox and DGLORT map become valid.
