# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_ptp.h

## Purpose
`idpf_ptp.h` declares the IDPF PTP data model, inline capability checks, PTP helper prototypes, and no-op/error stubs for builds without `CONFIG_PTP_1588_CLOCK`.

## Important APIs/Data Structures
Important structures are `struct idpf_ptp_cmd`, `struct idpf_ptp_dev_clk_regs`, `struct idpf_ptp_secondary_mbx`, `struct idpf_ptp_tx_tstamp_status`, `struct idpf_ptp_tx_tstamp`, `struct idpf_ptp_vport_tx_tstamp_caps`, `struct idpf_ptp`, and `struct idpf_ptp_dev_timers`. `enum idpf_ptp_access` records whether a feature is unavailable, direct BAR-backed, or mailbox-backed. `enum idpf_ptp_tx_tstamp_state` tracks Tx timestamp latch lifecycle.

The header declares PHC lifecycle, capability negotiation, clock get/set/adjust, vport timestamp capability queries, Tx timestamp retrieval/request, timestamp mode configuration, timestamp extension, and the timestamp work item.

## Control Flow
The header itself has only inline flow. `idpf_ptp_info_to_adapter()` recovers the adapter from `ptp_clock_info`. `idpf_ptp_is_vport_tx_tstamp_ena()` checks whether vport Tx timestamp capabilities were allocated. `idpf_ptp_is_vport_rx_tstamp_ena()` checks for adapter PTP state and device-clock read access. When `CONFIG_PTP_1588_CLOCK` is disabled, all PTP APIs compile to stubs that either return success for init/release-style calls or `-EOPNOTSUPP`/false/zero for feature operations.

## Dependencies
The header includes `<linux/ptp_clock_kernel.h>` and depends on IDPF core type declarations from includers. The compiled implementation in `idpf_ptp.c` depends on virtchnl PTP helpers for mailbox operations.

## Integration Points
`idpf_ethtool.c` uses this header for timestamp capability reporting and stats. `idpf_lib.c` uses it for PTP lifecycle and hwtstamp netdev operations. Tx/Rx datapath code uses timestamp capability checks and timestamp extension helpers. Device-specific register ops fill `idpf_ptp_dev_clk_regs` and command masks stored in `struct idpf_ptp`.

## Risks
The no-PTP stubs must match real prototypes exactly; this subset shows the disabled stub for `idpf_ptp_extend_ts()` accepting `u32 in_tstamp`, while the enabled prototype takes `u64 in_tstamp`, which is a type consistency risk. The inline Tx enable check only tests `vport->tx_tstamp_caps`, so allocation and capability flags must be kept consistent by initialization code. Bitfield packing in `struct idpf_ptp` stores several access enums in two bits, so enum values must remain within that range.

## Test/Build Signals
Build signals include successful compilation with PTP enabled and disabled. Runtime signals with PTP enabled include correct PHC registration, timestamp mode setup through hwtstamp APIs, Tx timestamp latch allocation, Rx timestamp extension, and graceful fallback to `-EOPNOTSUPP` when capabilities are absent.
