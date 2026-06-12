# Research: sources/linux/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.c

## Purpose

`debugfs_htt_stats.c` implements the ath11k debugfs interface for HTT extended statistics. It translates debugfs file operations into firmware HTT stats requests, waits for target-to-host responses, parses HTT TLVs, formats many tag-specific statistics structures into text, supports selected reset requests, and registers the per-PDEV debugfs files `htt_stats_type`, `htt_stats`, and `htt_stats_reset`.

## Important APIs and Data Structures

- `PRINT_ARRAY_TO_BUF()` is the common helper macro for formatting indexed counter arrays into the shared output buffer.
- `HTT_TLV_HDR_LEN` and HTT tag constants from `debugfs_htt_stats.h` define the TLV framing parsed from firmware responses.
- The many `htt_print_*_tlv()` helpers each cast a TLV payload to the matching `struct htt_*` type and append formatted counters to `struct debug_htt_stats_req::buf`.
- `ath11k_dbg_htt_ext_stats_parse()` is the central TLV dispatch callback. It maps `HTT_STATS_*_TAG` values to the corresponding `htt_print_*` formatter and ignores unknown tags.
- `ath11k_debugfs_htt_ext_stats_handler()` handles incoming HTT extended stats events from the DP/HTT receive path, validates the cookie, finds the owning `struct ath11k`, updates request completion state, parses TLVs, and completes the request when firmware marks the response done.
- `ath11k_prep_htt_stats_cfg_params()` fills `struct htt_ext_stats_cfg_params` for request types that require target-side selectors such as all HW queues, all TX queues, active peers, CCA cumulative stats, active VDEVs, or peer MAC address fields.
- `ath11k_debugfs_htt_stats_req()` sends the actual H2T request through `ath11k_dp_tx_htt_h2t_ext_stats_req()` and waits on a completion with a three-second timeout.
- `fops_htt_stats_type`, `fops_dump_htt_stats`, and `fops_htt_stats_reset` implement the user-visible debugfs files.

## Control Flow

Userspace first writes a numeric `enum ath11k_dbg_htt_ext_stats_type` value to `htt_stats_type`. The write handler rejects out-of-range values and the reset selector. Reading `htt_stats_type` reports the current selected type.

Opening `htt_stats` performs the stats collection. `ath11k_open_htt_stats()` rejects reset and peer-only request types for this generic file, locks `ar->conf_mutex`, requires `ATH11K_STATE_ON`, prevents concurrent dumps through `ar->debug.htt_stats.stats_req`, allocates `struct debug_htt_stats_req` plus a 512 KiB text buffer, stores the selected type, and calls `ath11k_debugfs_htt_stats_req()`. The request helper initializes completion state, builds a cookie from `HTT_STATS_MAGIC_VALUE` plus PDEV ID, prepares config words, sends the HTT request, and waits until the asynchronous handler completes or times out.

Firmware responses arrive through `ath11k_debugfs_htt_ext_stats_handler()`. The handler validates the cookie magic, extracts PDEV ID, resolves the matching radio, obtains the in-flight request object, records the firmware `DONE` bit under `ar->debug.htt_stats.lock`, iterates TLVs with `ath11k_dp_htt_tlv_iter()`, and signals completion once the final response fragment is seen. TLV iteration calls `ath11k_dbg_htt_ext_stats_parse()`, which dispatches tags to formatting helpers that append text and maintain `stats_req->buf_len`.

Reading `htt_stats` after open simply copies the completed text buffer to userspace. Releasing the file frees the request object and clears `ar->debug.htt_stats.stats_req`, allowing a later dump.

Writing `htt_stats_reset` sends a reset stats request using `ATH11K_DBG_HTT_EXT_STATS_RESET`; it computes the reset bit from `HTT_STAT_DEFAULT_RESET_START_OFFSET + type`, records the last reset type, and returns the write count on success.

## Dependencies

This file depends on Linux allocation and debugfs file-operation helpers, `core.h`, `dp_tx.h`, `dp_rx.h`, `debug.h`, and `debugfs_htt_stats.h`. It requires HTT TLV structure definitions, tag IDs, field masks, and array bounds from `debugfs_htt_stats.h` and related DP headers.

It integrates with `struct debug_htt_stats_req` and stats type enums from `debugfs.h`, with `ar->debug.htt_stats` state in the main ath11k structures, and with DP/HTT functions `ath11k_dp_tx_htt_h2t_ext_stats_req()` and `ath11k_dp_htt_tlv_iter()`.

## Integration Points

- Per-PDEV registration is called from `ath11k_debugfs_register()` in `debugfs.c` via `ath11k_debugfs_htt_stats_init()`.
- Response handling is called by the HTT event receive path when firmware emits an extended stats message.
- Request construction relies on firmware-compatible config words and cookies; response routing relies on the low cookie bits containing the PDEV ID.
- Formatter helpers expose a broad set of firmware statistics domains: PDEV TX/RX, HW queues, scheduler, TQM, TX data engine, ring interfaces, SFM/SRNG, peer stats, CCA, TWT, OBSS PD, backpressure, TX beamforming, OFDMA beamforming, PHY counters/stats, and peer control-path TX/RX.
- Debugfs userspace tools interact by writing `htt_stats_type`, reading `htt_stats`, and optionally writing/reading `htt_stats_reset`.

## Risks

- The formatter layer trusts TLV payloads to match the tag-specific structures. Bad firmware lengths or tag/schema drift can produce misleading output or out-of-bounds reads if the TLV iterator does not fully validate payload sizes.
- Most output helpers append with `scnprintf()` against a fixed 512 KiB buffer. They null-terminate locally, but truncation is possible for very large stats dumps.
- Only one HTT stats request is allowed per radio because `ar->debug.htt_stats.stats_req` is a single pointer. Concurrent opens return `-EAGAIN`.
- Timeout handling marks `stats_req->done = true` and returns `-ETIMEDOUT`; late firmware fragments after cleanup could race with request lifetime if the broader HTT event path does not serialize safely with `ar->debug.htt_stats.stats_req` clearing.
- Generic `htt_stats` rejects peer-specific types because it has no peer MAC input path. Adding support would need a separate debugfs input contract for `peer_addr`.
- `htt_stats_reset` shifts by `cfg0 + type`; new stats type values must remain compatible with the firmware reset bitmap width.

## Test and Build Signals

- Build signal: this file must compile with the HTT TLV structures and constants declared in `debugfs_htt_stats.h`; missing or renamed firmware tags will surface as compile errors in the dispatch switch or formatter casts.
- Registration signal: per-radio debugfs directories should contain `htt_stats_type`, `htt_stats`, and `htt_stats_reset` after `ath11k_debugfs_register()`.
- Request signal: writing a valid non-reset type to `htt_stats_type` then reading `htt_stats` should send an HTT H2T request, wait for completion, and return formatted tag sections.
- Error signals: invalid type writes return `-E2BIG`, reset type writes to `htt_stats_type` return `-EPERM`, opening while the radio is down returns `-ENETDOWN`, concurrent opens return `-EAGAIN`, and missing firmware completion returns `-ETIMEDOUT`.
- Reset signal: writing a valid stats type to `htt_stats_reset` should issue a reset request and update the readback value.
- Parser coverage signal: representative firmware TLVs for each supported `HTT_STATS_*_TAG` should produce nonempty, bounded, null-terminated text without increasing `buf_len` past `ATH11K_HTT_STATS_BUF_SIZE`.
