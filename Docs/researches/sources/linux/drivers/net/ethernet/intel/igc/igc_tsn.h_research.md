# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_tsn.h

## Purpose
This header exposes the igc TSN and frame-preemption interface to the rest of the driver. It also provides inline helpers for pMAC enable checks, MAC Merge verification packet handling on RX, and detection of transmitted SMD-V descriptors.

## Important APIs/Data Structures
- Constants `IGC_RX_MIN_FRAG_SIZE` and `SMD_FRAME_SIZE` define minimum receive fragment and MAC Merge SMD packet sizes.
- `enum igc_txd_popts_type` defines descriptor SMD values `SMD_V` and `SMD_R`.
- `DECLARE_STATIC_KEY_FALSE(igc_fpe_enabled)` gates frame-preemption fast paths.
- Exported functions include `igc_fpe_init()`, `igc_fpe_clear_preempt_queue()`, `igc_fpe_save_preempt_queue()`, `igc_fpe_get_supported_frag_size()`, `igc_tsn_offload_apply()`, `igc_tsn_reset()`, `igc_tsn_adjust_txtime_offset()`, and `igc_tsn_is_taprio_activated_by_user()`.
- `igc_fpe_handle_mpacket()` consumes RX descriptors and payload bytes to identify SMD-V/SMD-R verification messages.
- `igc_fpe_transmitted_smd_v()` checks the TX descriptor SMD popts field for SMD-V.

## Control Flow
Most control flow is inline. `igc_fpe_is_pmac_enabled()` first checks the static branch and then adapter MAC Merge state. `igc_fpe_handle_mpacket()` extracts the SMD type from RX descriptor status, ignores non-SMD packets, verifies that a valid SMD packet is exactly `SMD_FRAME_SIZE` and all zero bytes, then reports the corresponding ethtool MAC Merge event. It returns true for SMD-V and SMD-R descriptor types even when the payload validation does not generate an event, indicating that the caller should treat the packet as handled. `igc_fpe_transmitted_smd_v()` decodes TX descriptor `olinfo_status`.

## Dependencies
The header includes `<net/pkt_sched.h>` and requires igc descriptor bit masks, `struct igc_adapter`, `union igc_adv_rx_desc`, `union igc_adv_tx_desc`, `struct tc_mqprio_qopt_offload`, and ethtool MAC Merge APIs to be available through including translation units.

## Integration Points
The TSN implementation in `igc_tsn.c` provides the declared functions. RX paths can call `igc_fpe_handle_mpacket()` before normal packet delivery when pMAC mode is active. TX cleanup paths can call `igc_fpe_transmitted_smd_v()` to identify verification packets. Traffic-control and reset paths call the exported offload apply/reset helpers.

## Risks
The header closes with a comment naming `_IGC_BASE_H` rather than `_IGC_TSN_H`, which is cosmetic but can confuse audits. `igc_fpe_handle_mpacket()` returns true for recognized SMD descriptor types even if the packet length or zero-payload check fails; callers must intend to drop or consume malformed SMD packets. The static-key gate means tests must enable the branch as well as adapter MAC Merge state to exercise pMAC paths.

## Test/Build Signals
Build signals are unresolved descriptor masks or ethtool MAC Merge symbols. Runtime signals include successful MAC Merge verification state transitions when SMD-V/SMD-R zero frames arrive, no delivery of SMD frames as normal traffic, and correct TX cleanup classification of SMD-V descriptors.
