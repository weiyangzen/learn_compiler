# Research: sources/linux/drivers/gpu/drm/display/drm_dp_helper.c

## Purpose

`drm_dp_helper.c` is the central DRM DisplayPort helper implementation for source drivers that need common DP/eDP behavior. It provides exported helpers for link-training status interpretation, training delays, DPCD native AUX reads/writes, I2C-over-AUX, downstream branch capability parsing, sink descriptors and quirks, LTTPR handling, DSC and PCON capability/control helpers, eDP backlight control over AUX, SDP logging/packing, CRC capture, and link-bandwidth calculations.

The file sits below individual GPU drivers: drivers supply a `struct drm_dp_aux` with a hardware-specific `.transfer()` callback, then call these helpers to implement link bring-up, connector detection, EDID/DDC access, MST payload setup, bridge/protocol-converter configuration, and panel backlight control.

## Important APIs/Data Structures

- `struct dp_aux_backlight`: local wrapper connecting a Linux `backlight_device`, a `struct drm_dp_aux`, parsed `struct drm_edp_backlight_info`, and enabled state.
- `struct drm_dp_aux` usage: most helpers operate on AUX channels, including `aux->transfer`, `aux->hw_mutex`, `aux->ddc`, `aux->is_remote`, `aux->powered_down`, `aux->drm_dev`, CRC work state, and I2C defer/nack counters.
- Link-status helpers: `drm_dp_channel_eq_ok()`, `drm_dp_clock_recovery_ok()`, `drm_dp_post_lt_adj_req_in_progress()`, `drm_dp_get_adjust_request_voltage()`, `drm_dp_get_adjust_request_pre_emphasis()`, `drm_dp_get_adjust_tx_ffe_preset()`, and 128b/132b status checks decode `DP_LINK_STATUS_SIZE` snapshots.
- Training-delay helpers: `drm_dp_read_clock_recovery_delay()`, `drm_dp_read_channel_eq_delay()`, `drm_dp_128b132b_read_aux_rd_interval()`, `drm_dp_link_train_clock_recovery_delay()`, and LTTPR delay helpers translate DPCD interval fields into microsecond sleeps.
- AUX/DPCD APIs: `drm_dp_dpcd_probe()`, `drm_dp_dpcd_read()`, `drm_dp_dpcd_write()`, `drm_dp_dpcd_read_link_status()`, `drm_dp_dpcd_read_phy_link_status()`, `drm_dp_link_power_up()`, and `drm_dp_link_power_down()`.
- MST payload APIs: `drm_dp_dpcd_write_payload()`, `drm_dp_dpcd_clear_payload()`, and `drm_dp_dpcd_poll_act_handled()` update and poll the payload allocation table.
- Downstream/connector APIs: `drm_dp_read_dpcd_caps()`, `drm_dp_read_downstream_info()`, `drm_dp_downstream_is_type()`, `drm_dp_downstream_is_tmds()`, max/min clock and BPC helpers, YCbCr capability helpers, `drm_dp_downstream_mode()`, `drm_dp_subconnector_type()`, `drm_dp_set_subconnector_property()`, and sink-count helpers.
- AUX registration/I2C APIs: `drm_dp_remote_aux_init()`, `drm_dp_aux_init()`, `drm_dp_aux_register()`, and `drm_dp_aux_unregister()` set up the DDC adapter and optional AUX devnode.
- Descriptor/quirk data: `struct dpcd_quirk`, `dpcd_quirk_list`, `drm_dp_read_desc()`, and `drm_dp_dump_lttpr_desc()` map OUI/device IDs to `DP_DPCD_QUIRK_*` bits.
- DSC/LTTPR/PCON APIs: exported helpers parse DSC sink/branch fields, LTTPR common/PHY caps, PHY test patterns, PCON FRL state/configuration, PCON DSC encoder capabilities, PPS override control, and RGB-to-YCbCr conversion.
- eDP backlight APIs: `drm_edp_backlight_init()`, `drm_edp_backlight_set_level()`, `drm_edp_backlight_enable()`, `drm_edp_backlight_disable()`, and conditionally `drm_panel_dp_aux_backlight()`.
- Bandwidth APIs: `drm_dp_link_symbol_cycles()`, `drm_dp_bw_overhead()`, `drm_dp_bw_channel_coding_efficiency()`, and `drm_dp_max_dprx_data_rate()`.

## Control Flow

- Link-training status helpers are pure decoders: internal `dp_link_status()` and `dp_get_lane_status()` map DPCD register offsets into the compact `link_status` array, then exported functions test lane bits, interlane alignment bits, 128b/132b failure bits, and requested voltage/pre-emphasis/FFE fields.
- Training-delay selection flows through `__read_delay()`. It branches on DPRX vs LTTPR PHY, UHBR/128b132b vs 8b10b, and clock-recovery vs channel-equalization phase. It either uses cached receiver-cap bytes or reads the relevant DPCD interval register, then parses the field into a delay with fallback defaults on read failure.
- Native DPCD access flows through `drm_dp_dpcd_access()`: build a `drm_dp_aux_msg`, take `aux->hw_mutex`, fail immediately if powered down, call `aux->transfer()` up to 32 times, accept only native ACKs with full byte count, and preserve the first failure as the final error if retries are exhausted.
- Public DPCD reads add policy around the raw transaction. `drm_dp_dpcd_read()` may perform a throwaway probe read for local AUX channels, routes remote AUX reads through MST sideband helpers, and logs the transaction. Writes similarly use MST sideband for remote AUX and direct native AUX otherwise.
- I2C-over-AUX is implemented as an `i2c_algorithm`. `drm_dp_i2c_xfer()` translates `struct i2c_msg` requests into AUX I2C messages, optionally sends bare address packets, chunks transfers by `dp_aux_i2c_transfer_size`, drains partial replies, and sends a closing bare address transaction. `drm_dp_i2c_do_msg()` handles native/I2C ACK, NACK, DEFER, retry timing, write-status updates, and counters.
- AUX initialization and registration populate the embedded I2C adapter, lock callbacks, work item, owner/name/parent, optional AUX devnode, and finally register the I2C adapter. Unregistration removes the devnode and adapter.
- Downstream capability flows start with cached DPCD. `drm_dp_read_dpcd_caps()` reads base receiver caps, rejects revision zero, optionally replaces them with extended caps, and logs the final bytes. `drm_dp_read_downstream_info()` reads downstream port capability blocks only for branch devices with present downstream info. Later helpers interpret those cached byte arrays into type, clocks, BPC, conversion, non-EDID modes, and subconnector properties.
- MST payload helpers write payload table registers, wait for `DP_PAYLOAD_TABLE_UPDATED`, and poll `DP_PAYLOAD_ACT_HANDLED` with timeout handling.
- Descriptor handling reads sink or branch identity blocks, matches known OUI/device pairs against `dpcd_quirk_list`, stores quirk bits in `struct drm_dp_desc`, and emits debug output.
- LTTPR helpers read common/PHY registers, compensate for old sinks that corrupt large reads by falling back to byte-sized reads for older DPCD revs, compute repeater count/rate/lane caps, and switch transparent/non-transparent mode with rollback on failure.
- DSC and PCON helpers mostly parse or write DPCD fields. DSC functions translate encoded capability values into slice masks, BPC lists, throughput, line width, and precision. PCON functions configure HDMI FRL, read link status/mode/errors, manage DSC encoder PPS overrides, and set color conversion bits.
- eDP backlight initialization derives capability flags from eDP DPCD bytes, probes max brightness or luminance limits, reads current mode/level, and stores operational settings. Enable writes mode/frequency/bit-count/level and sets the AUX enable bit if supported; update callbacks bridge Linux backlight operations into these helpers.
- Bandwidth helpers compute symbol cycles, overhead multipliers, coding efficiency, and DPRX payload data rate from link lane count, pixel counts, bpp, DSC state, MST/UHBR/FEC/SSC flags, and link rate.

## Dependencies

- Linux core headers for backlight, delay/sleep, dynamic debug, errno, export, I2C, init/module parameters, polling, kernel math/minmax, scheduler, seq file output, and string helpers.
- DRM headers for DP helper definitions, MST helper remote-DPCD paths, EDID interpretation, fixed-point debug formatting, DRM logging, vblank/CRC capture, and panel integration.
- The local internal header `drm_dp_helper_internal.h` supplies AUX devnode init/register/unregister hooks or no-op stubs depending on `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV`.
- The file depends heavily on DPCD register and bit definitions, `struct drm_dp_aux`, `struct drm_dp_aux_msg`, `struct drm_dp_desc`, `struct drm_edp_backlight_info`, `struct drm_dp_vsc_sdp`, `struct dp_sdp`, and related enums from the public DP helper headers.
- Hardware-specific behavior is delegated to `aux->transfer()`. MST-specific remote DPCD behavior is delegated to `drm_dp_mst_dpcd_read()` and `drm_dp_mst_dpcd_write()`.

## Integration Points

- GPU display drivers call exported link-status and delay helpers during DP link training.
- Connector detection paths use DPCD cap reads, downstream info parsing, sink count checks, descriptor reads, subconnector property updates, EDID checksum response, and power up/down helpers.
- MST topology code integrates through remote AUX routing and the exported payload allocation helpers.
- I2C/DDC users see a normal `i2c_adapter` backed by AUX, making EDID and adapter-specific I2C transactions flow through this file.
- Debugfs/diagnostics integrate through dynamic debug classes, downstream `seq_file` output, descriptor dumps, VSC/AS SDP log helpers, and CRC capture work that feeds DRM CRTC CRC entries.
- Panel and bridge drivers can use the eDP backlight helpers directly or call `drm_panel_dp_aux_backlight()` when the backlight class device is available.
- HDMI protocol-converter paths use PCON FRL, DSC encoder, PPS, error-count, and RGB/YCbCr control helpers.
- Mode bandwidth validation can use the symbol-cycle, overhead, coding-efficiency, and DPRX data-rate helpers.

## Risks

- AUX retry and delay values encode real-world compatibility assumptions. Changing retry counts, sleep intervals, transfer sizes, or probe behavior can regress fragile monitors, hubs, adapters, or compliance tests.
- `drm_dp_dpcd_access()` requires full-byte native ACKs; hardware callbacks that return partial counts or mutate message fields unexpectedly can surface as `-EPROTO` or confusing retry behavior.
- I2C-over-AUX has complicated partial-transfer and DEFER handling. Bugs in MOT handling, write-status updates, zero-sized transaction behavior, or module parameter clamping can break EDID reads and DP-to-legacy adapters.
- Several helpers assume callers pass correctly sized DPCD capability arrays. Incorrect cached data or wrong offsets can silently produce wrong mode limits or link-training decisions.
- Remote AUX paths differ from local AUX paths; local probe workarounds are intentionally skipped for `aux->is_remote`, so changes must preserve SST/MST distinctions.
- eDP backlight code writes panel control registers and brightness/frequency parameters. Wrong capability interpretation can leave a panel dark, use the wrong scaling, or fight platform GPIO/PWM ownership.
- LTTPR handling contains compatibility workarounds for older DPCD revisions and transparent/non-transparent mode sequencing; simplifying reads or mode transitions risks repeater-chain failures.
- `drm_dp_pcon_frl_configure_2()` contains an unreachable post-write error check after an immediate `return drm_dp_dpcd_write_byte(...)`; any future edits should be careful not to assume the later `ret` block currently executes.
- Bandwidth math uses fixed-point and rounded integer arithmetic. Input validation exists for zero parameters, but changes can introduce overflow, off-by-one symbol rounding, or mismatched overhead accounting for MST/UHBR/FEC cases.

## Test/Build Signals

- The file exports many symbols with `EXPORT_SYMBOL`, so build coverage comes from `drm_display_helper` consumers and any GPU driver that links these helpers.
- Conditional compilation around `CONFIG_BACKLIGHT_CLASS_DEVICE` and `CONFIG_DRM_KMS_HELPER` controls whether `drm_panel_dp_aux_backlight()` and related backlight-device glue are built.
- Runtime knobs `dp_aux_i2c_speed_khz` and `dp_aux_i2c_transfer_size` are module parameters; changes in I2C behavior can be exercised by EDID/DDC and legacy adapter scenarios.
- In-file debug and error signals include `drm_dbg_dp()`, `drm_dbg_kms()`, `drm_dbg_kms_ratelimited()`, `drm_err()`, `DRM_DEBUG_KMS()`, `WARN()`, and `WARN_ON()` around invalid link data, AUX replies, CRC state, and bandwidth inputs.
- CRC support can be validated by starting/stopping DP sink CRC capture and observing CRTC CRC entries.
- There are no self-contained unit tests in this file. Practical validation should include kernel build/link checks for the display helper module, DP SST link training, MST remote DPCD/payload operations, EDID over I2C-over-AUX, eDP backlight probing/control where supported, DSC/PCON-capable sink paths, and UHBR/LTTPR link-training cases.
