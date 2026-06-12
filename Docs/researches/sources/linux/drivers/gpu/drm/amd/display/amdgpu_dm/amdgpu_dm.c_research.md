# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8f344f4b2fbe_0001: lines 1-8708
- chunk_dc0f472a68fe_0002: lines 8709-13717

## Synthesized Findings

### chunk_8f344f4b2fbe_0001 lines 1-8708

# Chunk Research: chunk_8f344f4b2fbe_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c`  
Line range: 1-8708

## Scope And Role

This chunk covers the first, large half of the AMDGPU Display Manager implementation. It introduces the DM bridge between DRM/KMS and AMD Display Core (DC), declares firmware names, registers the display IP block callbacks, initializes and tears down DC/DMUB/DMCU/display DRM objects, handles HPD/vblank/pageflip/DMUB interrupts, manages suspend/resume and GPU reset display state, builds DRM connectors/encoders/planes/CRTCs, exposes backlight and ABM controls, and converts DRM mode/plane/connector state into DC stream and plane state.

The requested range ends at line 8708 inside `amdgpu_dm_get_native_mode`; the helper's closing lines and the following common-mode generation code are outside this chunk.

## APIs And Entry Points

Display IP block lifecycle:

- `dm_early_init`, `dm_sw_init`, `dm_late_init`, `dm_hw_init`, `dm_hw_fini`, `dm_suspend`, `dm_resume`, `dm_sw_fini`, and `amdgpu_dm_early_fini` are wired into `amdgpu_dm_funcs`, which backs `dm_ip_block`.
- `amdgpu_dm_init` creates DC, initializes IRQ support, DMUB hardware, workqueues, FreeSync/color modules, HDCP, DMUB outbox notification handling, DRM objects, fake MST encoders, cursor dimensions, vblank support, and secure-display contexts.
- `amdgpu_dm_fini` reverses most of that state: workqueues, ISM, DRM private state, secure-display contexts, HDCP, DC callbacks and DMUB notification buffers, DMUB and boot CRC BOs, HPD RX workqueues, DC, CGS, FreeSync, and mutexes.
- `amdgpu_dm_initialize_drm_device` builds the KMS topology: mode config, planes, CRTCs, outbox IRQ, connectors, encoders, writeback connectors, boot-time link detection, backlight setup, PSR/Replay capability setup, panel orientation, and generation-specific IRQ handlers.

Firmware and DMUB/DMCU:

- `dm_init_microcode` selects a DMUB firmware image by DCE IP version and requests it.
- `load_dmcu_fw` requests older DMCU firmware for selected ASICs and records PSP firmware table entries.
- `dm_dmub_sw_init` creates `dmub_srv`, parses DMUB firmware metadata, calculates and allocates DMUB framebuffer windows, computes memory mapping, and optionally retrieves a VBIOS bounding box from DMUB.
- `dm_dmub_hw_init` copies firmware/VBIOS/BSS data into DMUB windows, initializes DMUB hardware, waits for auto-load, initializes DMCU/ABM where present, creates the DC DMUB service wrapper, and applies firmware-version sanity-check policy.
- `dm_dmub_hw_resume`, `dm_dmub_send_vbios_gpint_command`, and `dm_dmub_get_vbios_bounding_box` support resume and DMUB GPINT mailbox workflows.

Interrupt and event handlers:

- `dm_pflip_high_irq`, `dm_crtc_high_irq`, and `dm_vupdate_high_irq` deliver pageflip/vblank events, handle VRR-specific timestamp sequencing, update FreeSync BTR vmin/vmax, and work around missing flip interrupts when all planes are off.
- `dm_dcn_vertical_interrupt0_high_irq` is conditionally compiled for secure display CRC window handling.
- `dm_dmub_outbox1_low_irq` drains DMUB trace entries and notification messages, either invoking registered callbacks in IRQ context or queueing work.
- `dmub_aux_setconfig_callback`, `dmub_aux_fused_io_callback`, `dmub_hpd_callback`, `dmub_hpd_sense_callback`, and `dm_handle_hpd_work` process DMUB notifications.
- `handle_hpd_irq_helper`, `handle_hpd_irq`, `handle_hpd_rx_irq`, `schedule_hpd_rx_offload_work`, and `dm_handle_hpd_rx_offload_work` perform full HPD and HPD RX processing, including MST sideband events, automated DP tests, link-loss handling, HDMI debounce, HDCP CPIRQ, and DP CEC IRQ forwarding.
- `dce110_register_irq_handlers`, `dcn10_register_irq_handlers`, `register_outbox_irq_handlers`, and `register_hpd_handlers` bind hardware interrupt source IDs to DM/DC IRQ callbacks.

DRM/KMS object and state APIs:

- `amdgpu_dm_mode_config_init` installs mode config callbacks, initializes the DM atomic private object, creates properties, and initializes audio.
- `dm_atomic_get_state`, `dm_atomic_get_new_state`, `dm_atomic_create_state`, `dm_atomic_duplicate_state`, and `dm_atomic_destroy_state` own the private `dm_atomic_state` and its `dc_state`.
- `initialize_plane` creates DRM planes backed by `amdgpu_dm_plane_init`; `amdgpu_dm_crtc_init` is called from this chunk but implemented elsewhere.
- `amdgpu_dm_connector_funcs_reset`, `amdgpu_dm_connector_atomic_duplicate_state`, `amdgpu_dm_connector_atomic_set_property`, and `amdgpu_dm_connector_atomic_get_property` manage `dm_connector_state` fields for scaling, underscan, ABM, VCPI slots, and PBN.
- `amdgpu_dm_connector_detect`, `amdgpu_dm_connector_poll`, `amdgpu_dm_connector_mode_valid`, `amdgpu_dm_connector_atomic_check`, and `dm_encoder_helper_atomic_check` validate connector status, modes, HDR metadata changes, privacy/color/content changes, fixed-panel scaling, and MST bandwidth allocation.
- `amdgpu_dm_connector_late_register`, `amdgpu_dm_connector_unregister`, `amdgpu_dm_connector_destroy`, `amdgpu_dm_connector_funcs_force`, `create_eml_sink`, and `handle_edid_mgmt` register sysfs/AUX/debugfs resources, manage forced EDID sinks, and release connector resources.

Mode, stream, plane, and color conversion:

- `fill_dc_plane_info_and_addr`, `fill_dc_plane_attributes`, `fill_plane_color_attributes`, `fill_dc_dirty_rect`, and `fill_dc_dirty_rects` translate DRM framebuffer/plane state into DC plane format, tiling, address, scaling, blending, color space, color management, PSR dirty rectangles, and flip metadata.
- `fill_stream_properties_from_drm_display_mode`, `update_stream_scaling_settings`, `fill_audio_info`, `create_stream_for_sink`, `dm_validate_stream_and_context`, and `create_validate_stream_for_sink` translate DRM modes/connectors into DC streams, audio info, timing, output color space, DSC policy, VSC/HF-VSIF packets, and validation probes.
- `convert_color_depth_from_display_info`, `convert_dc_color_depth_into_bpc`, `adjust_colour_depth_from_display_info`, `get_output_color_space`, `get_output_content_type`, and `get_aspect_ratio` map DRM EDID/connector state into DC timing and output metadata.
- `get_highest_refresh_rate_mode` and `is_freesync_video_mode` support FreeSync video mode timing reuse by comparing modes that differ mainly in vertical timing.
- DSC helpers under `CONFIG_DRM_AMD_DC_FP` include `update_dsc_caps`, `apply_dsc_policy_for_edp`, `apply_dsc_policy_for_stream`, and `dm_update_mst_vcpi_slots_for_dsc`.

Backlight, panel, audio, and misc support:

- `amdgpu_dm_update_backlight_caps`, `get_brightness_range`, `convert_custom_brightness`, `convert_brightness_from_user`, `convert_brightness_to_user`, `amdgpu_dm_backlight_set_level`, `amdgpu_dm_backlight_get_level`, `amdgpu_dm_register_backlight_device`, and the backlight ops implement native eDP/LVDS backlight control over PWM or AUX.
- `panel_power_savings_show`, `panel_power_savings_store`, `amdgpu_dm_should_create_sysfs`, and `amdgpu_group` expose ABM panel power savings when allowed.
- `dm_set_panel_type`, `update_connector_ext_caps`, and `setup_backlight_device` derive eDP panel/backlight capabilities from VSDB, DPCD, luminance info, and panel quirks.
- `amdgpu_dm_audio_init`, `amdgpu_dm_audio_fini`, `amdgpu_dm_audio_component_get_eld`, and `amdgpu_dm_audio_eld_notify` expose HDMI/DP ELD data to the HDA audio component.
- `amdgpu_dm_fbc_init`, `dm_allocate_gpu_mem`, `dm_free_gpu_mem`, `amdgpu_dm_boot_time_crc_init`, `mmhub_read_system_context`, `detect_mst_link_for_all_connectors`, `resume_mst_branch_status`, `s3_handle_hdmi_cec`, `s3_handle_mst`, `amdgpu_dm_smu_write_watermarks_table`, and `dm_oem_i2c_hw_init` provide supporting allocation, MST, CEC, SMU, I2C, and memory-context setup.

## Control Flow

Boot sequencing starts with `dm_early_init`, which validates ATOM object-header availability, chooses legacy CRTC/HPD/DIG counts by ASIC or DCE IP version, installs `dm_display_funcs`, marks DC enabled, and requests DMUB firmware. `dm_sw_init` creates the CGS device, initializes the DM allocation list, initializes DMUB software state, and loads DMCU firmware if required. `dm_hw_init` then calls `amdgpu_dm_init`, initializes HPD, and registers OEM I2C if present. `dm_late_init` initializes ABM firmware support or DMUB ABM configuration and starts MST topology managers.

`amdgpu_dm_init` builds a `dc_init_data` structure from ASIC IDs, module parameters, debug masks, DMI quirks, MMIO offsets, DMUB-provided bounding-box data, SG display support, IPS defaults, and feature masks. After `dc_create`, it applies debug policy to the `dc` object, initializes DMUB hardware, calls `dc_hardware_init`, creates HPD/offload/work queues, configures APU address-space context, creates the FreeSync module, initializes color support, sets up HDCP and DMUB outbox callbacks, creates DRM objects, initializes vblank, and returns success. Any failure jumps to `amdgpu_dm_fini`.

DRM device initialization is topology-driven. Primary planes are created first in reverse order, then eligible overlay planes, then CRTCs. Outbox interrupts are registered for supported DCN IP versions before link objects are converted into writeback connectors or normal connector/encoder pairs. Each normal link is detected at boot, then `amdgpu_dm_update_connector_after_detect` updates `dc_sink`, EDID, CEC, FreeSync, backlight caps, and panel type. After all links are created and detected, DCE or DCN IRQ handlers are registered.

Runtime hotplug flow starts either from legacy HPD interrupts or DMUB outbox notifications. HPD callbacks locate the matching `amdgpu_dm_connector` by `dc_link`, take `hpd_lock`, reset HDCP state, detect connection type, optionally emulate forced connectors, debounce HDMI disconnect toggles, call `dc_link_detect`, update connector state, restore DRM connector state, and notify KMS hotplug listeners. HPD RX short pulses first call `dc_link_handle_hpd_rx_irq`; automated tests, MST sideband messages, and link-loss work are deferred to per-link workqueues, while sink-status changes may trigger full link detection and hotplug events in the IRQ handler tail.

Vblank/pageflip flow is split for fixed refresh and VRR. `dm_pflip_high_irq` consumes `amdgpu_crtc->event`, sends or queues the vblank event depending on whether VRR is in front porch, updates `last_flip_vblank`, and clears `pflip_status`. `dm_crtc_high_irq` handles writeback completion, vblank delivery for non-VRR, CRC work, FreeSync BTR updates, vmin/vmax scheduling, and the no-active-plane pageflip fallback. `dm_vupdate_high_irq` handles VRR vblank delivery after front porch and BTR update ordering for older ASICs.

Suspend/resume has two paths. Normal S3/S4 suspend caches a DRM atomic state, suspends CEC/MST, disables IRQs and ISM, flushes HPD RX work, powers DC and DMUB down, and may allow IPS in S0ix. Normal resume recreates the private `dc_state`, resumes DMUB/outbox/DC/ISM/IRQs, restores CEC/MST, redetects links, updates connectors, resumes the cached atomic state, probes MST topology, resumes late IRQs, writes watermarks, and emits a hotplug event. GPU-reset suspend instead snapshots `dc->current_state`, disables pflip/vblank/vupdate interrupts, commits zero streams, and suspends IRQs; reset resume reinitializes DMUB/DC, restores streams and planes from the cached DC state, re-enables interrupts, releases cached DC state, and reapplies backlight.

Mode validation and stream creation flow from DRM to DC. `amdgpu_dm_connector_mode_valid` may create an emulated EDID sink for forced connectors, duplicates the mode, sets CRTC info, and calls `create_validate_stream_for_sink`. That function creates a DC stream, validates it, validates MST mode support if applicable, validates a temporary stream-plus-plane DC context, and retries with lower bpc. For selected bandwidth failures it recursively retries YUV422 and then YUV420. Atomic connector/encoder checks separately force modesets for privacy, colorimetry, content type, HDR entry/exit, fixed-panel scaling, and MST VCPI allocation.

Plane update flow maps DRM plane state to DC state by choosing a DC surface pixel format, rotation, color attributes, tiling/address/DCC information, blending, scaling rectangles, color-management transfer state, layer index, and dirty rectangles. Dirty rectangle handling uses full-frame updates for cursor planes, rotations, unsupported damage policies, too many clips, or PSR/MPO cases that cannot be represented within `DC_MAX_DIRTY_RECTS`.

## State

Major state owned or mutated in this chunk:

- `adev->dm.dc`, `dmub_srv`, `dmub_fb_info`, `dmub_fw`, `fw_dmcu`, `dmub_bo`, `dmub_notify`, `fused_io`, `dmcub_fw_version`, `dmcu_fw_version`, `fw_inst_size`, and `bb_from_dmub` hold Display Core and firmware/DMUB resources.
- `adev->dm.ddev`, `adev->dm.adev`, `cgs_device`, `da_list`, and `dc_lock`/`audio_lock`/`dpia_aux_lock` provide the DM driver context and synchronization.
- `adev->mode_info.num_crtc`, `num_hpd`, `num_dig`, `gpu_vm_support`, `funcs`, `planes`, and DRM mode config fields are initialized based on ASIC capabilities.
- `adev->dm.atomic_obj` owns a private DRM atomic object whose state wraps a `struct dc_state *context`; duplicated states clone DC contexts and destruction releases them.
- Interrupt state lives in `adev->dm.vblank_params`, `vupdate_params`, `pflip_params`, `vline0_params`, `dmub_outbox_params`, registered `amdgpu_irq_src` objects, and per-CRTC `dm_irq_params`.
- Connector state includes `dc_link`, `dc_sink`, `dc_em_sink`, `drm_edid`, `timing_requested`, `timing_changed`, `fake_enable`, `hpd_lock`, `mst_mgr`, `mst_root`, `mst_output_port`, `dm_dp_aux`, `notifier`, `hdmi_hpd_debounce_work`, `hdmi_prev_sink`, `bl_idx`, FreeSync mode cache, DSC settings, and YUV force flags.
- Backlight state is stored in `backlight_caps[]`, `backlight_dev[]`, `backlight_link[]`, `brightness[]`, `actual_brightness[]`, and `num_of_edps`.
- Suspend/reset state uses `dm->cached_state` for DRM atomic suspend and `dm->cached_dc_state` for GPU-reset DC restoration.
- HPD RX workqueue state is per-link: `hpd_rx_offload_wq[]`, `aconnector`, flags for in-progress MST message and link-loss handling, and workqueue/spinlock objects.
- Audio state includes `mode_info.audio`, `dm.audio_component`, `dm.audio_registered`, and per-connector `audio_inst`.
- Several module parameters and global masks control behavior: `amdgpu_dc_feature_mask`, `amdgpu_dc_debug_mask`, `amdgpu_sg_display`, `amdgpu_audio`, `amdgpu_backlight`, `amdgpu_dm_abm_level`, `amdgpu_damage_clips`, `amdgpu_freesync_vid_mode`, and `amdgpu_dc_visual_confirm`.

Reference-counted DC objects are common. The chunk retains/releases `dc_sink`, `dc_stream_state`, `dc_plane_state`, and `dc_state` objects explicitly, with `DEFINE_FREE` helpers used in a few local scopes. DRM objects use DRM core cleanup paths plus explicit `kfree` for DM-owned wrappers.

## Dependencies

This chunk sits at the boundary of several subsystems:

- AMD Display Core APIs: `dc_create`, `dc_destroy`, `dc_hardware_init`, `dc_resume`, `dc_set_power_state`, `dc_commit_streams`, `dc_state_*`, `dc_stream_*`, `dc_link_*`, `dc_dsc_*`, `dc_validate_*`, `dc_interrupt_set`, `dc_setup_system_context`, and many DC data structures.
- DMUB service APIs: `dmub_srv_*`, `dc_dmub_srv_*`, `dc_stat_get_dmub_notification`, DMUB firmware headers, GPINT command definitions, outbox notification enums, and DMUB trace structures.
- DRM/KMS APIs: atomic helpers, connector/encoder/plane/crtc helpers, MST helpers, DP AUX/CEC helpers, HDMI infoframes, EDID parsing, color/HDR/content/scaling properties, vblank/event helpers, writeback connectors, privacy screen state, and mode validation.
- AMDGPU core APIs: CGS, BO allocation/free, IRQ registration, firmware request/release, PSP firmware table accounting, power management, SMU watermark programming, ATOM BIOS parsing, scratch registers, IP version helpers, reset status, and device flags.
- Local AMDGPU DM modules: `amdgpu_dm_irq`, `amdgpu_dm_plane`, `amdgpu_dm_crtc`, `amdgpu_dm_mst_types`, `amdgpu_dm_hdcp`, `amdgpu_dm_wb`, `amdgpu_dm_psr`, `amdgpu_dm_replay`, `dm_helpers`, color management, FreeSync module, and debugfs support.
- Kernel services: workqueues, completions, spinlocks, mutexes/scoped guards, component framework, backlight, ACPI video, power supply, PCI, firmware loading, and sysfs attributes.

Many APIs called from this range are declared elsewhere in the same file after line 8708 or in neighboring DM source files, including atomic commit/check implementation, connector/encoder initialization, connector mode enumeration, I2C creation, FreeSync reset/cap updates, PSR/Replay helpers, MST fairness calculation, and final connector mode-list augmentation.

## Risks And Edge Cases

- The lifecycle paths are tightly ordered. `amdgpu_dm_init` creates DC before many workqueues and callbacks, while `amdgpu_dm_fini` tears down workqueues, DC callbacks, DMUB notification buffers, DC, CGS, and FreeSync. Any new early-return path must preserve cleanup for partially initialized objects.
- DMUB setup has multiple memory windows and firmware-size offsets. Incorrect `inst_const`, BSS, VBIOS, PSP header, or `fw_inst_size` handling can corrupt the DMUB framebuffer layout or fail PSP/direct firmware load paths.
- `dm_dmub_sw_init` and error paths allocate `dmub_srv`, `dmub_bo`, and `dmub_fb_info` progressively. Some failures return directly and rely on later fini paths; changes here risk leaks or double frees if ownership assumptions are altered.
- HPD handling is concurrent across IRQ context, DMUB outbox work, delayed HDMI debounce work, per-link HPD RX workqueues, DRM polling, and suspend/resume flushing. Correct use of `hpd_lock`, `dc_lock`, spinlocks, and work cancellation is critical.
- HDMI HPD debounce compares cached and redetected sinks to suppress spurious hotplug events. This depends on correct `dc_sink_retain`/`dc_sink_release` handling for `hdmi_prev_sink` and on not racing connector destruction.
- `amdgpu_dm_update_connector_after_detect` mutates `dc_sink`, EDID, CEC, FreeSync caps, backlight caps, panel type, and content-protection state under DRM mode config locking except during poll-worker paths. Sink equality, MST special cases, forced connectors, and EDID management are easy to regress.
- Suspend/resume paths manipulate both DRM atomic state and DC state. `dm_destroy_cached_state` deliberately releases duplicated DC streams/planes so atomic check recreates them. Missing a release or retaining an old stream can leave stale DC state or refcount warnings.
- GPU reset restore assumes `cached_dc_state` still represents the pre-reset stream/plane topology while link encoder assignments are copied from current state. This is sensitive to DC internal assignment semantics.
- Pageflip completion has VRR-specific front-porch behavior. Calling `drm_crtc_accurate_vblank_count` at the wrong time or delivering the event from the wrong IRQ can produce incorrect timestamps or sequence numbers.
- Vblank/vupdate/FreeSync BTR updates differ by ASIC family. The ordering split before and after `AMDGPU_FAMILY_AI` is intentional; moving BTR code can break VRR behavior on pre-DCE12 or newer hardware.
- `dm_allocate_gpu_mem` adds allocations to `da_list`, while `dm_free_gpu_mem` deletes during list iteration. The current code breaks immediately after deletion; future multi-entry cleanup must use safe iteration.
- Backlight conversion mixes user-scale brightness, firmware PWM units, AUX nits/millinits, ACPI defaults, quirk masks, OLED/AUX policy, and custom luminance curves. Division by `max - min` assumes validated ranges.
- Plane format conversion and dirty rectangle generation are strict. Unsupported formats return `-EINVAL`; too many damage clips or rotations force full-frame updates. Incorrect dirty rect indexing can exceed `DC_MAX_DIRTY_RECTS` or under-update PSR SU panels.
- Stream validation recursively toggles `force_yuv422_output` and `force_yuv420_output` for fallback. This state is stored on the connector and must be restored after recursive attempts.
- MST bandwidth state is shared across DRM MST topology state and DM connector state. `pbn`, `vcpi_slots`, DSC enablement, and PBN dividers must stay synchronized with generated DC streams.
- The file uses many compile-time feature guards (`CONFIG_DRM_AMD_SECURE_DISPLAY`, `CONFIG_DRM_AMD_DC_FP`, `CONFIG_DEBUG_FS`, `CONFIG_ACPI`, `AMD_PRIVATE_COLOR`). Behavior and required cleanup differ by build configuration.
- `amdgpu_dm_connector_funcs_force` and `create_eml_sink` assign `aconnector->drm_edid` from new EDID reads without freeing a previous pointer in the visible code path; callers must ensure this path is not repeatedly leaking or overwriting live EDID ownership.
- `amdgpu_dm_get_native_mode` begins in this chunk and the line range stops inside its `list_for_each_entry` block, so conclusions about its final fallback/side effects require the next chunk.

## Unresolved Cross-Chunk References

- The chunk ends before the rest of `amdgpu_dm_get_native_mode` and before helpers that add common fixed-panel modes. The complete connector mode-list construction cannot be described from this range alone.
- The main atomic commit and atomic check implementations are declared near the top but not present in this range: `amdgpu_dm_atomic_setup_commit`, `amdgpu_dm_atomic_commit_tail`, and `amdgpu_dm_atomic_check`.
- Connector and encoder creation helpers are declared but defined later or elsewhere: `amdgpu_dm_connector_init`, `amdgpu_dm_encoder_init`, `amdgpu_dm_connector_get_modes`, `create_i2c`, and `amdgpu_set_panel_orientation`.
- FreeSync state reset and timing comparison are referenced but outside this visible implementation: `reset_freesync_config_for_crtc` and `is_timing_unchanged_for_freesync`.
- Many local module calls are implemented outside this chunk, including CRTC initialization/IRQ helpers, plane scaling/buffer/color helpers, MST topology and DSC fairness helpers, HDCP workqueue helpers, PSR/Replay capability setup, ISM enable/disable, color property creation, and debugfs initialization.
- The report cannot resolve final per-file behavior for stream commitment, plane programming after atomic validation, or connector mode enumeration because those code paths continue beyond line 8708.


### chunk_dc0f472a68fe_0002 lines 8709-13717

# Chunk Research: chunk_dc0f472a68fe_0002

Source: `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c`
Line range: 8709-13717

## Scope

This chunk covers the latter part of DRM connector mode probing and the central AMDGPU Display Manager atomic check/commit path. It starts in the tail of `amdgpu_dm_get_native_mode()` and includes connector mode generation, connector initialization helpers, I2C/DDC plumbing, HDMI-CEC setup, encoder/connector init, IRQ/vblank management, HDCP update decisions, stream/plane/audio/writeback commit helpers, CRTC/plane state validation for DC, cursor mode selection, MST/DSC validation integration, FreeSync capability parsing from EDID/VSDB, timing-sync triggering, register access wrappers, and synchronous DMUB AUX/config/fused-I/O helpers.

## APIs And Entry Points

- `amdgpu_dm_connector_get_modes()` is the connector helper `.get_modes` target reached from the connector helper table outside this chunk. It builds the probed mode list from EDID, no-EDID fallbacks, common panel modes, analog common modes, FreeSync video modes, and FBC setup.
- `amdgpu_dm_connector_init_helper()` initializes common DRM connector fields and properties after `drm_connector_init_with_ddc()`: polling, scaling, underscan, max bpc, content type, colorspace, HDR metadata, VRR capability, HDCP content protection, eDP panel/privacy properties, HPD debounce, and connector-local defaults.
- `amdgpu_dm_initialize_hdmi_connector()`, `amdgpu_dm_connector_init()`, `amdgpu_dm_get_encoder_crtc_mask()`, and `amdgpu_dm_encoder_init()` build the DRM connector/encoder objects and bind them to DC links and DDC services.
- `amdgpu_dm_atomic_setup_commit()` is the DRM mode config `.atomic_commit_setup` hook. It delegates MST dependency setup and precomputes CRTC color management state when needed.
- `amdgpu_dm_atomic_commit_tail()` is the DRM mode config `.atomic_commit_tail` hook. It is the main hardware programming tail for a checked atomic state.
- `amdgpu_dm_atomic_check()` is the DRM mode config `.atomic_check` hook. It constructs and validates the DM/DC state, handles stream and plane add/remove, cursor mode policy, MST/DSC accounting, and decides whether the commit is `UPDATE_TYPE_FULL` or `UPDATE_TYPE_FAST`.
- `dm_restore_drm_connector_state()` is exported in-file for hotplug/headless restore flows; it can synthesize a commit via `dm_force_atomic_commit()`.
- `amdgpu_dm_update_freesync_caps()` is a visible helper used by EDID update/probing paths to maintain connector FreeSync/Adaptive Sync capability state and the DRM VRR property.
- `amdgpu_dm_trigger_timing_sync()`, `dm_write_reg_func()`, `dm_read_reg_func()`, `amdgpu_dm_process_dmub_aux_transfer_sync()`, `amdgpu_dm_execute_fused_io()`, `amdgpu_dm_process_dmub_set_config_sync()`, `dm_execute_dmub_cmd()`, and `dm_execute_dmub_cmd_list()` are lower-level DC/DMUB integration APIs visible in this chunk.

## Connector Mode And Property Flow

The chunk begins with the tail of `amdgpu_dm_get_native_mode()`, which records the first preferred mode from `connector->probed_modes` into `amdgpu_encoder->native_mode` after EDID modes are sorted by `amdgpu_dm_connector_ddc_get_modes()`.

Panel common-mode support is built around `common_modes[]`, `amdgpu_dm_create_common_mode()`, and `amdgpu_dm_connector_add_common_modes()`. eDP/LVDS connectors can receive additional lower-resolution modes cloned from the native mode, with preferred status cleared and duplicate dimensions skipped. This path increments `amdgpu_dm_connector->num_modes` as modes are added.

`amdgpu_dm_connector_ddc_get_modes()` resets `probed_modes`, uses `drm_edid_connector_add_modes()`, sorts modes before native-mode selection, and then restores FreeSync caps because EDID mode addition resets display info. If no EDID is present, `amdgpu_dm_connector_get_modes()` adds at least 640x480, conditionally adds 1920x1080 for 128b/132b DP link encoding, and adds all common no-EDID modes for analog DAC-load-detected sinks.

FreeSync video modes are generated by `add_fs_modes()`: it finds the highest refresh mode for the preferred resolution, derives alternate vertical totals for a fixed table of common video refresh rates, rejects illegal timings, duplicates modes, clears preferred, marks driver type, and avoids exact duplicates. `amdgpu_dm_connector_add_freesync_modes()` gates this on the `amdgpu_freesync_vid_mode` module option, EDID presence, valid DC sink/link, DC VRR support, non-analog paths, and a min/max vfreq range greater than 10 Hz.

`amdgpu_set_panel_orientation()` is a panel-only helper that briefly invokes mode probing under the DRM mode config mutex so it can use the native mode dimensions when setting DRM panel orientation quirks.

## I2C, Connector, And Encoder Initialization

`amdgpu_dm_i2c_xfer()` adapts Linux I2C messages into DC `i2c_command` payloads, using either `dc_submit_i2c_oem()` or `dc_submit_i2c()` depending on the adapter. It allocates one payload per message, maps direction/address/length/data fields, returns `num` on DC success, and otherwise returns `-EIO`.

`create_i2c()` allocates `struct amdgpu_i2c_adapter`, initializes module ownership, parent device, algorithm callbacks, adapter name, DDC service, and OEM flag. `amdgpu_dm_connector_init()` owns registering that adapter with `devm_i2c_add_adapter()`, initializing the DRM connector with DDC, attaching helper funcs and encoder, then initializing HDMI-CEC and DP-specific connector state when appropriate.

`amdgpu_dm_connector_init_helper()` depends on initialized connector funcs because it may call the connector reset callback to allocate default connector state before attaching state-backed properties. It also sets `base.state->max_bpc` and `max_requested_bpc` to 16 after attaching the max-bpc property for non-MST-root connectors.

`amdgpu_dm_get_encoder_crtc_mask()` maps `adev->mode_info.num_crtc` to a possible CRTC bitmask, capped at six CRTCs. `amdgpu_dm_encoder_init()` initializes the DRM encoder as TMDS, applies this mask, assigns `encoder_id`, and adds encoder helper funcs.

## Atomic Commit Control Flow

`amdgpu_dm_atomic_commit_tail()` performs the checked state commit in this order:

1. Trace begin, update legacy modeset state, and wait for MST atomic dependencies.
2. If a DM private state and DC context exist, call `amdgpu_dm_commit_streams()` to program stream topology.
3. Update HDCP state via `amdgpu_dm_update_hdcp()`.
4. Apply connector-only stream updates for non-modeset scaling, ABM, HDR metadata, and HDMI broadcast RGB/output color space changes.
5. Enable interrupts for newly active/modeset CRTCs, retain streams, copy stream pointers into IRQ params, handle VRR transitions, and reapply debug CRC settings.
6. Decide whether async flips allow skipping wait-for-vblank.
7. Commit plane/cursor/flip updates per active stream with `amdgpu_dm_commit_planes()`.
8. Enable writeback jobs after plane programming.
9. Notify audio ELD changes.
10. Restore eDP backlight values when DC reset brightness.
11. Send any DRM events not consumed by pageflip handling, signal HW done, optionally wait for flip done, clean up planes, release reserved VRAM unless suspending, drop runtime PM refs for disabled CRTCs, mark runtime PM busy, and trace finish.

`amdgpu_dm_commit_streams()` first disables writeback on old writeback connectors, turns off interrupts and releases DC streams for active CRTCs being disabled or modeset, computes timestamping constants, processes CRTC enable/reset bookkeeping, disables PSR/Replay for modeset/reset, commits the DC stream array with `dc_commit_streams()`, updates `acrtc->otg_inst` from stream status, and restores backlight levels after modeset.

`amdgpu_dm_commit_planes()` builds a heap-allocated bundle of DC surface, plane, scaling, flip, and stream updates. It handles native cursor disable during cursor overlay transition, collects changed primary/overlay plane updates, fills scaling and flip address info, computes PSR-SU dirty rect changes, updates FreeSync state for primary flips, throttles flips around vblank/VRR rules, prepares pageflip events under `event_lock`, flushes vblank-control work before hardware updates, disables PSR/Replay before non-fast or VRR updates, applies DC timing adjust if FreeSync bounds changed, calls `update_planes_and_stream_adapter()`, refreshes pageflip IRQ state if active plane count changed, and re-enables self-refresh when appropriate.

`amdgpu_dm_commit_audio()` emits removal notifications when connector CRTC assignment or modeset state changes, then addition notifications after new stream status exposes an audio instance. It protects `aconnector->audio_inst` with `adev->dm.audio_lock`.

`dm_set_writeback()` allocates and fills a `dc_writeback_info` from the writeback framebuffer and current stream pipe, adds writeback to the DC stream, marks the CRTC writeback state pending, and queues the DRM writeback job. `dm_clear_writeback()` removes stream writeback slot 0.

## Atomic Check And Validation Flow

`amdgpu_dm_atomic_check()` begins with `drm_atomic_helper_check_modeset()`, marks CRTC connector changes for ABM/scaling changes, saves DSC-independent mode-change flags, adds affected MST DSC CRTCs when DSC-capable modesets occur, verifies LUT sizes, adds affected connectors/planes for modeset/color/VRR/forced-DSC changes, and ensures all primary/overlay planes for modified CRTCs are present so z-order and fast updates are consistent.

After `drm_atomic_normalize_zpos()`, cursor mode is selected per CRTC with `dm_crtc_get_cursor_mode()`. Overlay cursor mode is required when an underlying plane is YUV, scaled differently, has active color pipeline state, or the cursor would cover holes. DCN 4.0.1/4.2.0 are forced to native mode, while non-DCN hardware rejects overlay cursor mode.

The state mutation phase then removes modified planes in descending zpos, disables streams via `dm_update_crtc_state(..., false)`, enables streams via `dm_update_crtc_state(..., true)`, and adds modified planes in descending zpos. Plane reset decisions in `should_reset_plane()` are conservative: older ASICs with modesets, writeback jobs, GPU reset, CRTC reassignment, cursor-mode changes, color management changes, zpos changes, modesets, add/remove of other primary/overlay planes, scaling/rotation/blend/alpha/colorspace/HDR pipeline changes, format changes, and tiling/modifier changes all force DC plane remove/add and global validation.

`dm_update_crtc_state()` creates and validates new DC streams for enabled CRTCs, fills HDR static metadata, handles FreeSync video front-porch-only transitions that can avoid full modesets, removes old streams from the DM atomic context on disable, adds new streams on enable, updates scaling, ABM, color management checks, and FreeSync config. It uses `*lock_and_validation_needed` to signal when the DM private DC state must be globally locked and validated.

`dm_update_plane_state()` skips native cursor planes after validating cursor constraints, removes old DC planes when reset is needed, creates new DC plane states, fills DC plane attributes, adds planes to the DC state, marks MPO requests for overlay planes, and sets full surface update flags. If enabling a cursor overlay fails with `-EINVAL`, it falls back to native cursor mode after validating native cursor constraints.

After optional DSC prevalidation, DRM plane checks run. Native cursor restrictions are rechecked, including DCN401/420 rotation/scaling rejection. Legacy cursor updates may become async updates and return early before global validation. Scaling/underscan changes set `lock_and_validation_needed`; MST slot info is updated according to link encoding. Full validation obtains the DM atomic state, acquires all modeset locks and waits for outstanding commits via `do_aquire_global_lock()`, computes MST DSC configs, updates VCPI slots, runs `drm_dp_mst_atomic_check()`, and validates DC global state. Fast updates free the DM private state from the DRM atomic state to avoid carrying an unused DC context. Finally, async flips are rejected for full validation or memory-type changes, and each new CRTC receives `UPDATE_TYPE_FULL` or `UPDATE_TYPE_FAST`.

## IRQ, VRR, PSR, HDCP, And Event State

`manage_dm_interrupts()` maps an AMDGPU CRTC id to IRQ type, configures vblank offdelay based on ASIC generation and APU/DGPU status, enables vblank and pageflip/vline0 IRQs for selected DCE versions when a stream is active, and disables them plus vblank when the stream is removed. `dm_update_pflip_irq_state()` reapplies the current pageflip IRQ setting to hardware after active plane count changes.

Pageflip event state is protected by `event_lock`. `prepare_flip_isr()` asserts the lock, moves `base.state->event` into `acrtc->event`, sets `pflip_status` to submitted, and clears the CRTC state's event pointer so later helpers do not send it twice. Cursor-only events are also stolen under the same lock when active planes exist.

`update_stream_irq_parameters()` and `update_freesync_state_on_stream()` mirror FreeSync/VRR config into `acrtc->dm_irq_params` for IRQ handlers, build VRR info packets, adjust vmin/vmax for old hardware or timing changes, and update adaptive sync packets for PCON whitelist or replay-mode VSDB cases. `amdgpu_dm_handle_vrr_transition()` holds or drops a vblank reference and toggles vupdate IRQs when VRR transitions between active and inactive.

`amdgpu_dm_enable_self_refresh()` gates PSR/Replay setup and entry. It decrements connector `sr_skip_count` on fast updates, sets `allow_sr_entry`, and can enable Replay or PSR SU when VRR is inactive, secure-display CRC windows are not active, dirty rects have been stable for more than 500 ms, and connector policy allows PSR.

`is_content_protection_different()` is the HDCP policy decision helper. It treats HDCP content-type changes, mode changes, stream re-enable, HPD/headless S3/DPMS update flags, and protection state transitions as reasons to update or restart encryption, while suppressing redundant ENABLED-to-DESIRED and DESIRED/ENABLED no-op transitions. `amdgpu_dm_update_hdcp()` uses that result to reset displays with missing streams, persist MST connector HDCP state in the link-indexed workqueue, choose `enable_encryption`, and call `hdcp_update_display()`.

## FreeSync And EDID Parsing

`get_freesync_config_for_crtc()` derives per-CRTC `mod_freesync_config` from connector `freesync_capable`, connector min/max vfreq, current mode refresh, and DRM `vrr_enabled`. It sets `stream->ignore_msa_timing_param` when VRR is supported and preserves fixed FreeSync video mode when already configured.

`is_timing_unchanged_for_freesync()` recognizes front-porch-only vertical timing changes where clock, resolution, horizontal timings, hskew, vscan, and vsync pulse width stay constant while vtotal/vsync positions move. `set_freesync_fixed_config()` computes fixed refresh in microhertz from mode clock/htotal/vtotal and marks VRR fixed-active.

EDID CEA parsing has two backends: `parse_edid_cea_dmcu()` sends 8-byte chunks through legacy DMCU parser calls and retrieves AMD VSDB results at the end; `parse_edid_cea_dmub()` sends chunks through `dm_edid_parser_send_cea()`, which builds a DMUB EDID CEA command and handles ACK or AMD VSDB replies. `parse_edid_cea()` serializes either backend under `adev->dm.dc_lock`.

`parse_edid_displayid_vrr()` scans DisplayID extensions for dynamic video timing range data and updates DRM monitor min/max vfreq. `parse_hdmi_amd_vsdb()` finds a CEA extension and invokes the parser. `get_amd_vsdb()` reads the already-decoded DRM AMD VSDB display info.

`amdgpu_dm_update_freesync_caps()` updates DRM EDID display info, handles missing EDID/sink by clearing min/max and capability, checks DC VRR support, pulls DisplayPort/eDP ranges from monitor range when invalid MSA timing is allowed, handles eDP replay-mode VSDB, parses HDMI AMD VSDB ranges, handles PCON whitelist adaptive sync with SDP v1.3 packing, optionally reads/sets MCCS VCP, disables FreeSync if HDMI/PCON MCCS requirements are not met, writes `dm_connector_state->freesync_capable`, disables Replay support when FreeSync is not capable, and updates the DRM VRR-capable property.

## DMUB, Register, And AUX Helpers

`amdgpu_dm_trigger_timing_sync()` updates all current DC streams with `force_timing_sync`, recomputes per-frame CRTC master sync, and triggers DC sync under `dc_lock`.

`dm_write_reg_func()` and `dm_read_reg_func()` are DC register callbacks. They optionally guard address zero, exit IPS for hardware access, use CGS register access, and trace read/write counters. Reads assert and return zero if DMUB register-helper gather is in progress without burst-write mode.

`amdgpu_dm_process_dmub_aux_transfer_sync()` serializes DPIA AUX transfers with `dpia_aux_lock`, starts an async DC/DMUB AUX transfer, waits up to 10 seconds on `dmub_aux_transfer_done`, maps notification results and replies into the caller payload, reinitializes the completion, and returns reply length or `-1`.

Fused I/O uses `amdgpu_dm_execute_fused_io()` as a locked wrapper around `execute_fused_io()`. The latter validates DDC line, submits a DMUB command list with reply wait, waits for a matching identifier completion in `dev->dm.fused_io[ddc_line]`, copies the reply into the first request, or marks timeout and sends an abort command via `abort_fused_io()`.

`amdgpu_dm_process_dmub_set_config_sync()` serializes DMUB set-config commands on the same AUX lock, handles immediate completion or completion wait, writes operation status from `dmub_notify`, and reinitializes the completion for async cases. `dm_execute_dmub_cmd()` and `_list()` are thin wrappers over `dc_dmub_srv_cmd_run*()`.

## State And Dependencies

Major mutable state touched in this chunk includes:

- DRM connector state: probed modes, display info, connector properties, content protection, HDCP content type, max bpc, DPMS, VRR-capable property, privacy-screen provider, writeback job state.
- `struct amdgpu_dm_connector`: `num_modes`, `dc_link`, `dc_sink`, `dc_em_sink`, `i2c`, HPD debounce fields, `audio_inst`, `min_vfreq`, `max_vfreq`, `freesync_vid_base`, `vsdb_info`, `pack_sdp_v1_3`, `as_type`, `sr_skip_count`, PSR policy flags, MST fields, and DDC/MCCS-related sink caps.
- DRM/DM CRTC state: `stream`, `abm_level`, FreeSync config, VRR info packet, `vrr_supported`, `freesync_vrr_info_changed`, `active_planes`, `cursor_mode`, `mpo_requested`, `update_type`, color management transfer functions, DSC force flags, and mode-change flags.
- `struct amdgpu_crtc`: `enabled`, `otg_inst`, `hw_mode`, pageflip event/status, cursor dimensions, writeback flags, and `dm_irq_params` including stream pointer, FreeSync config, VRR params, active plane count, CRC/window state, and self-refresh entry policy.
- DM/DC global state: `dm->dc_lock`, `dm->audio_lock`, `dpia_aux_lock`, `dc_state` stream/plane context, `active_vblank_irq_count`, backlight arrays, `force_timing_sync`, DMUB notification/completion buffers, and fused-I/O synchronization slots.

External dependencies are heavy: DRM atomic helpers, DRM EDID/DisplayID parsing helpers, DRM MST/DSC helpers, DC stream/plane/global validation APIs, DC link/DDC/DMUB services, HDCP workqueue helpers, FreeSync module helpers, PSR/Replay helpers, AMDGPU IRQ/runtime PM/TTM helpers, backlight helpers, and trace/debug facilities.

## Risks And Edge Cases

- The chunk is lock-sensitive. `event_lock`, `dc_lock`, `audio_lock`, `dpia_aux_lock`, connector mode config mutex, and global modeset locks protect different state. Incorrect ordering or missing lock coverage can race IRQ handlers, DMUB completions, or concurrent commits.
- `amdgpu_dm_commit_planes()` uses stack-like arrays inside a heap bundle sized by `MAX_SURFACES`; correctness depends on atomic check ensuring no more surfaces are committed than the arrays support.
- The fast-update path in `amdgpu_dm_atomic_check()` manually removes the DM private object from `state->private_objs`. Any future code assuming a DM private state exists for fast updates risks use-after-free or NULL assumptions.
- `amdgpu_dm_crtc_mem_type_changed()` appears to call `drm_atomic_get_plane_state(state, plane)` for both old and new plane state, so the intended old/new memory-type comparison may be suspect unless this helper returns the desired state in this kernel tree. This is a visible risk for async flip validation.
- Cursor mode selection accesses plane framebuffers while checking enabling/disabling and format changes; it assumes states considered for format/scale comparison have valid framebuffers in those branches.
- `dm_set_writeback()` assigns `wb_info->writeback_source_plane = pipe->plane_state` after scanning for a matching pipe, but this chunk shows no explicit NULL check if no matching pipe is found.
- `amdgpu_dm_i2c_xfer()` returns `-EIO` for missing DDC pin, allocation failure, and DC submit failure, so callers cannot distinguish transport absence from allocation or hardware errors.
- EDID CEA parsing sends fixed 8-byte chunks and assumes the caller passes a full 128-byte block. Length validation exists in `dm_edid_parser_send_cea()`, but parser loops do not handle non-multiple-of-8 lengths in a tailored way.
- Several hardware workarounds are ASIC-version-specific: vblank offdelay, pageflip IRQ get/put, overlay cursor support, DCN401/420 cursor restrictions, DCC/tiling cursor checks, and writeback warmup. Version mistakes can cause hangs, blanking, or missed events.
- HDCP state mutation intentionally rewrites `new_con_state->content_protection` in decision helpers. This is subtle because a "check if different" routine also normalizes desired/enabled state.
- Runtime PM references are acquired in stream enable paths and dropped by disabled-CRTC count at commit tail. Mismatched enable/disable accounting would affect runtime suspend behavior.

## Unresolved Cross-Chunk References

- The opening lines are the tail of `amdgpu_dm_get_native_mode()`, whose header and setup begin immediately before this chunk at line 8690.
- Connector function/helper tables that call `amdgpu_dm_connector_get_modes()`, `amdgpu_dm_atomic_setup_commit()`, `amdgpu_dm_atomic_commit_tail()`, and `amdgpu_dm_atomic_check()` are defined outside this chunk.
- `dm_atomic_get_state()`, `dm_atomic_destroy_state()`, and the DM private-object lifecycle are outside this range and are essential to understanding the atomic context ownership model.
- Stream creation and validation helpers such as `create_validate_stream_for_sink()`, `dm_validate_stream_and_context()`, `amdgpu_dm_crtc_modeset_required()`, `modereset_required()`, `update_stream_scaling_settings()`, `fill_hdr_info_packet()`, `get_output_color_space()`, `amdgpu_dm_check_crtc_color_mgmt()`, and `amdgpu_dm_update_crtc_color_mgmt()` are referenced but defined elsewhere.
- Plane helpers including `fill_dc_plane_info_and_addr()`, `fill_dc_dirty_rects()`, `amdgpu_dm_plane_fill_dc_scaling_info()`, `fill_dc_plane_attributes()`, `amdgpu_dm_plane_helper_check_state()`, `amdgpu_dm_plane_handle_cursor_update()`, `amdgpu_dm_plane_get_cursor_position()`, and `amdgpu_dm_plane_is_video_format()` are outside this chunk.
- FreeSync helpers `get_highest_refresh_rate_mode()` and `is_freesync_video_mode()` are defined before this chunk; their behavior is partially inspected because this chunk calls them repeatedly.
- DSC/MST helpers `pre_validate_dsc()`, `compute_mst_dsc_configs_for_state()`, `dm_update_mst_vcpi_slots_for_dsc()`, `dm_mst_get_pbn_divider()`, and MST connector setup/destruction live outside this line range.
- PSR/Replay helpers (`amdgpu_dm_link_setup_replay()`, `amdgpu_dm_link_setup_psr()`, `amdgpu_dm_replay_enable/disable*()`, `amdgpu_dm_psr_enable/disable*()`) and secure-display CRC helpers are external.
- HDCP helpers and workqueue structures (`hdcp_reset_display()`, `hdcp_update_display()`, `struct hdcp_workqueue`) are external and determine the actual encryption operations.
- DMUB notification producers for AUX, set-config, and fused I/O completions are outside this chunk; this range only waits for and consumes their completion state.
- `dm_acpi_process_phy_transition_interlock()` is a stub in this chunk and has no implementation here.

