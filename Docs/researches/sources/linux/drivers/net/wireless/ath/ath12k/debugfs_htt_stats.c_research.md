# Research: sources/linux/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4c15e594d174_0001: lines 1-5977
- chunk_20d9965cf393_0002: lines 5978-6441

## Synthesized Findings

### chunk_4c15e594d174_0001 lines 1-5977

# Chunk Research: chunk_4c15e594d174_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`
Line range: 1-5977

## Scope

This chunk contains the file header, includes, shared formatting helpers, nearly all HTT extended-stat TLV printer implementations, and the first part of the HTT stats tag dispatcher `ath12k_dbg_htt_ext_stats_parse()`. It is debugfs-oriented formatting code: firmware-provided HTT stats TLVs are cast to concrete little-endian structures, decoded, and appended into `struct debug_htt_stats_req->buf` for later debugfs exposure. The chunk ends mid-switch in `ath12k_dbg_htt_ext_stats_parse()` after the `HTT_STATS_LATENCY_CNT_TAG` case; the rest of the dispatcher and debugfs file operations are outside this line range.

## APIs And Entry Points

- Local buffer helpers:
  - `print_array_to_buf_index()` appends indexed `__le32` arrays as `index:value` pairs with optional header/footer and a caller-provided starting index.
  - `print_array_to_buf()` is the zero-based wrapper.
  - `print_array_to_buf_s8()` formats signed 8-bit arrays with explicit starting index.
- RU and puncturing string helpers:
  - `ath12k_htt_ax_tx_rx_ru_size_to_str()` and `ath12k_htt_be_tx_rx_ru_size_to_str()` map AX/BE RU-size enums to text.
  - `ath12k_tx_ru_size_to_str()` selects AX or BE decoding from `enum ath12k_htt_stats_ru_type`.
  - `ath12k_htt_get_punct_dir_type_str()`, `ath12k_htt_get_punct_ppdu_type_str()`, and `ath12k_htt_get_punct_pream_type_str()` map puncturing enum fields to display strings.
- TLV printer family: every `ath12k_htt_print_*_tlv()` or `htt_print_*_tlv()` in this chunk accepts `(const void *tag_buf, u16 tag_len, struct debug_htt_stats_req *stats_req)`, validates enough TLV length for fixed structures in many cases, decodes the structure, appends text with `scnprintf()`, and updates `stats_req->buf_len`.
- Dispatcher:
  - `ath12k_dbg_htt_ext_stats_parse(struct ath12k_base *ab, u16 tag, u16 len, const void *tag_buf, void *user_data)` begins at line 5794. It casts `user_data` to `struct debug_htt_stats_req *` and dispatches `HTT_STATS_*_TAG` values to matching printers. The `ab` parameter is unused in the visible section.

## TLV Coverage In This Chunk

The visible printers cover these major HTT stats domains:

- TX PDEV common, underrun, flush, SIFS, SIFS histogram, control-path TX, MU PPDU distribution, and channel switch timing.
- Scheduler and TXQ stats: TX scheduler common, per-TXQ scheduler, posted/reaped commands, SU scheduling order, ineligibility, and supercycle triggers.
- Hardware and reset health: PDEV error counters, interrupt misc counters, WHAL TX counters, hardware WAR arrays, DMAC reset stats, PHY stats/counters/reset/TPC stats, and channel-switch history.
- TQM and TX datapath: TQM common/error/gen/list/pdev stats, TX DE common/EAPOL/classify/classify-failed/status/enqueue/discard/completion stats.
- TX self-generated frames: common, AC/AX/BE counts, AC/AX/BE error counts, and AC/AX/BE scheduler-status/flag-error arrays.
- Shared firmware structures: HTT string TLV, SRING stats, SFM common/client/user stats.
- MU/OFDMA and beamforming: MU-MIMO scheduler/group/MPDU stats, CCA counters/histories, sounding stats, OBSS PD stats, TXBF per-rate stats, OFDMA AX NDPA/NDP/BRP/steer/steer-MPDU stats, BE OFDMA rate stats, scheduler OFDMA stats, and MBSSID control-frame stats.
- RX-facing stats: RX PDEV FW stats, UL OFDMA trigger/user stats, UL MU-MIMO trigger stats, RX FSE stats, RX PDEV rate and rate-extension stats.
- Newer/MLO/RTT feature areas: PDEV TDMA, MLO scheduler, MLO IPC, RTT responder/init/hardware/TBR queued/TBR command-result stats.
- Misc rate and table stats: PER-by-rate, AST entries, puncture stats, TX PDEV rate stats, and histogram stats.

## Control Flow

Most functions follow a common straight-line pattern:

1. Cast `tag_buf` to the expected `struct ath12k_htt_*_tlv` type.
2. Load `buf`, `len`, and `buf_len = ATH12K_HTT_STATS_BUF_SIZE` from `stats_req`.
3. For fixed-size TLVs, return early if `tag_len < sizeof(*typed_tlv)`.
4. Convert little-endian words using `le32_to_cpu()`, `__le32_to_cpu()`, `le32_get_bits()`, `u32_get_bits()`, or `ath12k_le32hilo_to_u64()`.
5. Append one or more human-readable lines to the stats output buffer.
6. Store the new length back to `stats_req->buf_len`.

Variable-length array TLVs often derive an element count from `tag_len >> 2`, sometimes clamped with `min_t()` to a known maximum. Examples include underrun/flush/SIFS arrays, scheduler command arrays, TQM histogram arrays, SFM user arrays, HW WAR arrays, and several rate/histogram arrays.

Several printers contain mode-dependent branching:

- `htt_print_tx_pdev_mu_ppdu_dist_stats_tlv()` selects AC/AX/BE headings and prefixes from `hw_mode`.
- `ath12k_htt_print_tx_pdev_mu_mimo_mpdu_stats_tlv()` switches by `tx_sched_mode` and then bounds `user_index` against AC, AX, or OFDMA user limits before printing user-scoped counters.
- `ath12k_htt_print_tx_sounding_stats_tlv()` branches across AC, AX, BE, and common sounding modes and prints mode-specific bandwidth/user layouts, including BE 320 MHz fields.
- `ath12k_htt_print_tx_per_rate_stats_tlv()` branches by RC mode to choose DL/UL SU, MU-MIMO, or OFDMA headings and label semantics. RU-size output is only emitted for OFDMA modes when `ru_type` is not invalid, with AX or BE RU-size count selected by `ru_type`.
- `ath12k_htt_print_puncture_stats_tlv()` decodes direction, PPDU type, and preamble type through helper string functions and iterates puncturing-pattern counters.
- `ath12k_htt_print_chan_switch_stats_tlv()` clamps firmware `switch_count`, skips empty history, and prints channel-switch records in reverse chronological order.

The dispatcher starts a large `switch (tag)`. Within this chunk it maps early and mid-range `HTT_STATS_*_TAG` enum values to the corresponding local printers through `case` labels and `break`s. The first visible portion covers TX PDEV, scheduler, HW, TQM, TX DE, TX selfgen, string/SRING/SFM, RX firmware, MU-MIMO, CCA, sounding, OBSS PD, and begins latency cases. The switch is incomplete in this chunk.

## State And Data Ownership

- The only mutable shared object threaded through the visible printers is `struct debug_htt_stats_req`, specifically:
  - `stats_req->buf`: caller-owned output buffer.
  - `stats_req->buf_len`: append offset updated by each printer.
- This chunk does not allocate or free the output buffer; allocation/lifetime is outside the visible line range.
- It reads firmware-provided TLV memory via `tag_buf` and does not retain pointers after return.
- No locking appears in this chunk. Synchronization, if needed, is expected at the caller/debugfs request layer outside or after this chunk.
- All printer functions are `static`, so their intended API surface is internal to this translation unit. The parser is also `static` and is likely registered as a callback by later code in the same file.
- Local stack buffers appear in format-heavy functions:
  - `char str_buf[ATH12K_HTT_MAX_STRING_LEN]` in MU PPDU distribution and DLPAGER formatting.
  - `char data[ATH12K_HTT_MAX_STRING_LEN]` in the string TLV printer.

## Dependencies

- Kernel facilities: `linux/vmalloc.h`, `scnprintf()`, `snprintf()`, `memset()`, integer types, endian helpers, bitfield helpers, and `min_t()`.
- ath12k local headers:
  - `core.h` provides core `struct ath12k_base`, `struct ath12k`, and embeds the debug stats request pointer in driver state.
  - `debug.h` supplies ath12k debug infrastructure.
  - `debugfs_htt_stats.h` provides `ATH12K_HTT_STATS_BUF_SIZE`, `struct debug_htt_stats_req`, HTT tag enums, TLV struct definitions, and the many counter-size/bitmask constants used by the printers.
  - `dp_tx.h` and `dp_rx.h` provide datapath-related type/constant context used by HTT stats structures.
- Firmware ABI dependency is strong: every cast from `tag_buf` assumes the HTT stats TLV layout in `debugfs_htt_stats.h` matches the firmware payload for the received `HTT_STATS_*_TAG`.

## Risks And Edge Cases

- Buffer accounting is mostly bounded by `scnprintf()`, but functions repeatedly pass `buf + len` and `buf_len - len` without a global guard that `len <= buf_len`. If `stats_req->buf_len` ever reaches or exceeds `ATH12K_HTT_STATS_BUF_SIZE`, unsigned subtraction can underflow and pointer arithmetic can move beyond the buffer.
- Some variable-length array printers trust firmware-provided element counts more than the fixed struct layout:
  - `ath12k_htt_print_txbf_ofdma_ax_ndpa_stats_tlv()`, `_ndp_stats_tlv()`, `_brp_stats_tlv()`, and `_steer_stats_tlv()` read `num_elems_*` from the TLV and iterate without visibly clamping it to the actual trailing array capacity or to `tag_len`.
  - `ath12k_htt_print_pdev_rtt_tbr_cmd_res_stats_tlv()` iterates `tbr_num_sch_cmd_result_buckets` from the TLV without a visible upper bound in this chunk.
  - Some simple array printers use `tag_len >> 2` directly without subtracting fixed headers; this is safe only if the corresponding TLV struct is pure array or the ABI intentionally reports array-only length.
- `print_array_to_buf_s8()` unconditionally decrements `index` after the loop. If called with `array_len == 0`, `index` becomes negative before the bounds check. No calls are visible in this chunk, but future use should guard zero-length arrays.
- Several functions manually remove trailing commas by `len--` or `str_buf[str_buf_len - 1] = '\0'`. These are correct only when at least one element was appended. Where element counts can be zero from firmware, this can erase prior output or write before the intended string segment.
- `htt_print_pdev_ctrl_path_tx_stats_tlv()` appears to test `if (len < sizeof(*htt_stats_buf)) return;` instead of `if (tag_len < sizeof(*htt_stats_buf)) return;`. Since `len` is the current output-buffer offset, this check does not validate input TLV size and may incorrectly skip or allow parsing depending on prior output length.
- `ath12k_htt_print_hw_stats_intr_misc_tlv()` prints `hw_intr_name` as `%s` from firmware-provided TLV memory. This assumes the field is NUL-terminated within the received struct.
- Integer loop variables are often `u8`, while element counts may be `u16` or `u32`. If a firmware count exceeds 255 and is not clamped to a smaller constant, `u8` loop wraparound can cause incorrect iteration or hangs. Many constants are probably small, but the safety relies on header definitions and ABI constraints.
- This code is diagnostic, but malformed firmware events can still affect kernel memory safety because the parser runs in the driver and reads raw TLV payloads.

## Unresolved Cross-Chunk References

- `ath12k_dbg_htt_ext_stats_parse()` is cut off at line 5977. The continuation starting at line 5978 completes the remaining `case` labels, default handling, and `return 0`.
- The actual HTT event handler, request issuance, debugfs file operations, buffer allocation/freeing, completion signaling, and registration functions begin after this chunk and determine how `stats_req->buf`, `stats_req->buf_len`, and parser invocation are synchronized.
- `struct debug_htt_stats_req`, all HTT TLV structures, enum values, and size constants are defined in `debugfs_htt_stats.h`; this chunk depends on them but does not define them.
- `ath12k_le32hilo_to_u64()` and signed endian helper `a_sle32_to_cpu()` are used but defined elsewhere.
- Because this chunk is nearly the full file but not the end, any whole-file assessment must merge this with the tail chunk that contains `ath12k_debugfs_htt_ext_stats_handler()`, debugfs read/write/open/release handlers, reset handling, and debugfs registration.


### chunk_20d9965cf393_0002 lines 5978-6441

# Chunk Research: chunk_20d9965cf393_0002

Source: `sources/linux/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`
Line range: 5978-6441

## Scope

This chunk contains the tail of `ath12k_dbg_htt_ext_stats_parse()`, the HTT extended-stats event handler, the debugfs file operations for selecting, dumping, and resetting HTT stats, and `ath12k_debugfs_htt_stats_register()`.

## APIs and Entry Points

- `ath12k_dbg_htt_ext_stats_parse(struct ath12k_base *ab, u16 tag, u16 len, const void *tag_buf, void *user_data)` is already opened in the previous chunk. Lines 5978-6103 complete its `switch (tag)` and return `0` unconditionally.
- `ath12k_debugfs_htt_ext_stats_handler(struct ath12k_base *ab, struct sk_buff *skb)` handles `HTT_T2H_MSG_TYPE_EXT_STATS_CONF` events from `ath12k_dp_htt_htc_t2h_msg_handler()` in `dp_htt.c`.
- `ath12k_read_htt_stats_type()` and `ath12k_write_htt_stats_type()` implement debugfs `htt_stats_type`.
- `ath12k_debugfs_htt_stats_req(struct ath12k *ar)` sends the host-to-target HTT extended-stats request and waits for completion.
- `ath12k_open_htt_stats()`, `ath12k_release_htt_stats()`, and `ath12k_read_htt_stats()` implement debugfs `htt_stats`.
- `ath12k_write_htt_stats_reset()` implements debugfs `htt_stats_reset`.
- `ath12k_debugfs_htt_stats_register(struct ath12k *ar)` creates the three per-pdev debugfs files:
  - `htt_stats_type`, mode `0600`
  - `htt_stats`, mode `0400`
  - `htt_stats_reset`, mode `0200`

## TLV Dispatch Covered in This Chunk

The parse callback maps these HTT stats tags to formatter helpers:

- Latency profiler: `HTT_STATS_LATENCY_PROF_STATS_TAG`.
- RX UL trigger/user stats: `HTT_STATS_RX_PDEV_UL_TRIG_STATS_TAG`, `HTT_STATS_RX_PDEV_UL_OFDMA_USER_STATS_TAG`, `HTT_STATS_RX_PDEV_UL_MUMIMO_TRIG_STATS_TAG`.
- RX FSE stats: `HTT_STATS_RX_FSE_STATS_TAG`.
- TXBF and OFDMA AX sounding/steering stats: `HTT_STATS_PDEV_TX_RATE_TXBF_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_NDPA_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_NDP_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_BRP_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_STEER_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_STEER_MPDU_STATS_TAG`.
- DLPAGER stats: `HTT_STATS_DLPAGER_STATS_TAG`.
- PHY stats and reset/TPC counters: `HTT_STATS_PHY_STATS_TAG`, `HTT_STATS_PHY_COUNTERS_TAG`, `HTT_STATS_PHY_RESET_STATS_TAG`, `HTT_STATS_PHY_RESET_COUNTERS_TAG`, `HTT_STATS_PHY_TPC_STATS_TAG`.
- SOC/common TXRX stats: `HTT_STATS_SOC_TXRX_STATS_COMMON_TAG`.
- Per-rate and AST stats: `HTT_STATS_PER_RATE_STATS_TAG`, `HTT_STATS_AST_ENTRY_TAG`.
- PDEV puncture, DMAC reset, scheduler algorithm, BE OFDMA rate, MBSSID control-frame, TX/RX rate, histogram, TDMA, MLO scheduler/IPC, RTT responder/initiator/hardware/TBR, TX HWQ common, and channel-switch stats.

Unknown tags fall through `default` and are ignored. The parser does not return an error for unknown or unhandled tags.

## Control Flow

For an HTT extended-stats response:

1. `ath12k_debugfs_htt_ext_stats_handler()` casts `skb->data` to `struct ath12k_htt_extd_stats_msg`.
2. The 64-bit cookie is decoded. The upper 32 bits must match `ATH12K_HTT_STATS_MAGIC_VALUE`; otherwise the event is warned and dropped.
3. The lower 32 bits of the cookie are used as `pdev_id`.
4. Under RCU, `ath12k_mac_get_ar_by_pdev_id()` finds the target `struct ath12k`.
5. The active request pointer is read from `ar->debug.htt_stats.stats_req`; if there is no active request, the event is ignored.
6. Under `ar->data_lock`, the handler extracts the `DONE` bit from `msg->info1` into `stats_req->done` and remembers whether it should complete the waiter.
7. It extracts the stats data length from `msg->info1`, rejects lengths larger than `skb->len`, then calls `ath12k_dp_htt_tlv_iter()` over `msg->data` with `ath12k_dbg_htt_ext_stats_parse()` and `stats_req` as user data.
8. If the response carried `DONE`, the handler completes `stats_req->htt_stats_rcvd`.

For a userspace stats dump:

1. Userspace writes a stats type and optional four config parameters to `htt_stats_type`.
2. Opening `htt_stats` checks the selected type, verifies the hardware state is `ATH12K_HW_STATE_ON`, rejects concurrent requests, allocates `struct debug_htt_stats_req` plus a 512 KiB flexible output buffer, snapshots the type/config, and sends a request.
3. `ath12k_debugfs_htt_stats_req()` initializes completion state, records target pdev id, builds a cookie from the magic value and pdev id, optionally copies nonzero config parameters into `struct htt_ext_stats_cfg_params`, and calls `ath12k_dp_tx_htt_h2t_ext_stats_req()`.
4. The open path waits up to `3 * HZ` for the target to report `DONE`.
5. Reads of `htt_stats` copy `stats_req->buf` to userspace using `simple_read_from_buffer()`.
6. Release frees the request and clears `ar->debug.htt_stats.stats_req`.

For reset:

1. Userspace writes a stats type number to `htt_stats_reset`.
2. The reset path rejects out-of-range types and `ATH12K_DBG_HTT_EXT_STATS_RESET` itself.
3. It sets `cfg0` to `HTT_STAT_DEFAULT_RESET_START_OFFSET`, derives a config word position from `(type >> 5) + 1`, sets one bit in `cfg1`, `cfg2`, or `cfg3`, and sends `ATH12K_DBG_HTT_EXT_STATS_RESET` with cookie `0`.
4. On success it records the reset type in `ar->debug.htt_stats.reset`.

## State and Synchronization

- Persistent debugfs state lives in `ar->debug.htt_stats`:
  - `type` is the selected extended stats type.
  - `cfg_param[4]` are optional request parameters.
  - `reset` stores the last reset stats type.
  - `stats_req` points to the single active dump request.
- Per-open request state lives in `struct debug_htt_stats_req`:
  - `done`, `override_cfg_param`, `pdev_id`, `type`, `cfg_param[4]`, `htt_stats_rcvd`, `buf_len`, and flexible `buf[]`.
- `wiphy_lock()` serializes debugfs type/config changes, request allocation/release, and reset sending.
- `ar->data_lock` protects `stats_req->done` updates against timeout-side inspection.
- RCU protects lookup of `struct ath12k` by pdev id in the asynchronous HTT event handler.
- Only one stats dump can be active per `ar`; a second open of `htt_stats` returns `-EAGAIN`.

## Dependencies

- HTT message and stats definitions from `debugfs_htt_stats.h`, especially `struct ath12k_htt_extd_stats_msg`, `ATH12K_HTT_T2H_EXT_STATS_INFO1_DONE`, `ATH12K_HTT_T2H_EXT_STATS_INFO1_LENGTH`, cookie masks, reset bitmap helpers, and `struct debug_htt_stats_req`.
- Debugfs/VFS helpers: `simple_open`, `simple_read_from_buffer`, `struct file_operations`.
- Kernel user-copy/parsing helpers: `copy_from_user()`, `sscanf()`, `kstrtou32_from_user()`.
- Request transmission: `ath12k_dp_tx_htt_h2t_ext_stats_req()` in `dp_htt.c`, which builds `HTT_H2T_MSG_TYPE_EXT_STATS_CFG`.
- HTT TLV iteration: `ath12k_dp_htt_tlv_iter()`.
- Device lookup and pdev identity: `ath12k_mac_get_ar_by_pdev_id()` and `ath12k_mac_get_target_pdev_id()`.
- Hardware state from `struct ath12k_hw` via `ath12k_ar_to_ah()`.
- Buffer formatting depends on all formatter helpers in earlier chunks, each appending into `stats_req->buf` and updating `stats_req->buf_len`.

## Risks and Edge Cases

- `ath12k_debugfs_htt_ext_stats_handler()` compares the advertised stats payload length against `skb->len`, not the available bytes after the fixed `struct ath12k_htt_extd_stats_msg` header. If `len` is intended to describe only `msg->data`, this check may allow a malformed message whose data length exceeds the remaining skb payload.
- `ath12k_open_htt_stats()` reads `ar->debug.htt_stats.type` before taking `wiphy_lock()`, then uses that pre-lock value later. A concurrent write to `htt_stats_type` could change the stored type between the initial read and the locked snapshot of config parameters.
- In `ath12k_write_htt_stats_reset()`, `cfg_params.cfg1 = 1 << (cfg_params.cfg0 + type)` uses a signed/int `1` and an unmasked shift for the first 32-bit bucket. This is safe only if all types landing in that case imply a shift below 32; the surrounding `param_pos` calculation suggests that intent, but the invariant is external to the line.
- The reset bitmap helper macros use `1 << offset` even for the 64-bit-style helper name. The destination fields are `u32`, so this may be intentional, but the naming can be misleading for reviewers.
- The parser ignores unknown tags silently and still returns success. That is resilient to firmware additions but can hide unsupported/mismatched TLVs in debug output.
- Formatter helpers share a fixed 512 KiB request buffer. Most helpers use `scnprintf()`, and `ath12k_read_htt_stats()` clamps by `ATH12K_HTT_STATS_BUF_SIZE`, but truncation is possible if a large response spans many TLVs.
- `stats_req` lifetime depends on the debugfs open/release path and the target completing before release. The file operations prevent concurrent dump opens, but asynchronous HTT events arriving after timeout or near release depend on `stats_req` being cleared under `wiphy_lock()` while the event handler reads it under RCU without taking that lock.

## Unresolved Cross-Chunk References

- The start of `ath12k_dbg_htt_ext_stats_parse()` and many earlier tag cases are outside this chunk, including the callback signature setup and the first half of the tag dispatch.
- All formatter helpers called by the tag dispatch are defined earlier in this source file and need their own chunk reports for exact field-level parsing, endian conversion, and buffer updates.
- The enum values for all HTT stats tags are defined outside this chunk, mostly in HTT/debugfs headers.
- The exact semantics of `cfg_param[0..3]` are target/stat-type-specific and not resolved in this chunk.
- The exact target response behavior for multi-segment stats, status bits in `info1`, and reset bitmap placement is defined by firmware/HTT protocol comments and request-building code outside this chunk.

