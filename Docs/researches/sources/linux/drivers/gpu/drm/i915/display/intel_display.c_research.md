# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display.c

## Purpose
`intel_display.c` is the central Intel i915 display modeset and atomic commit implementation. It validates DRM atomic state, derives pipe/transcoder configuration, sequences platform-specific CRTC enable/disable operations, commits plane and pipe updates, initializes display output encoders, and exposes common helpers for mode validation, pipe state readout, link M/N programming, joiner pipe handling, PHY/port classification, power-domain tracking, and scanout workarounds.

The file is explicitly multi-generation. It dispatches through `struct intel_display_funcs` tables for i9xx, Valleyview/Cherryview, PCH-split, DDI, and Gen9+ style display hardware, while keeping common atomic state checking and commit sequencing in one place.

## Important APIs and Data Structures
- `struct intel_crtc_state` is the main per-pipe configuration object. This file reads and writes fields such as `hw.mode`, `hw.adjusted_mode`, `hw.pipe_mode`, `pipe_src`, `cpu_transcoder`, `output_types`, `pipe_bpp`, `port_clock`, `dp_m_n`, `fdi_m_n`, `joiner_pipes`, `dsc`, `splitter`, `vrr`, `cmrr`, `active_planes`, `enabled_planes`, `use_dsb`, and `use_flipq`.
- `struct intel_atomic_state` wraps DRM atomic state and carries global display state through check, swap, commit, and cleanup.
- `struct intel_display_funcs` selects platform hooks: `.get_pipe_config`, `.crtc_enable`, `.crtc_disable`, `.commit_modeset_enables`, `.get_initial_plane_config`, and `.fixup_initial_plane_config`.
- Public commit/check entry points include `intel_atomic_check()` and `intel_atomic_commit()`.
- CRTC sequencing helpers include `intel_enable_transcoder()`, `intel_disable_transcoder()`, `i9xx_crtc_enable()`, `valleyview_crtc_enable()`, `ilk_crtc_enable()`, `hsw_crtc_enable()`, `i9xx_crtc_disable()`, `ilk_crtc_disable()`, and `hsw_crtc_disable()`.
- Pipe configuration helpers include `intel_modeset_pipe_config()`, `intel_modeset_pipe_config_late()`, `intel_crtc_compute_config()`, `intel_crtc_compute_pipe_src()`, `intel_crtc_compute_pipe_mode()`, `intel_crtc_compute_pixel_rate()`, `intel_set_transcoder_timings()`, and `intel_set_pipe_src_size()`.
- State readout and verification use `intel_crtc_get_pipe_config()`, `intel_encoder_get_config()`, `intel_crtc_readout_derived_state()`, and `intel_pipe_config_compare()`.
- Joiner support is represented by `joiner_pipes` plus helpers such as `intel_crtc_is_bigjoiner_primary()`, `intel_crtc_is_bigjoiner_secondary()`, `intel_crtc_is_ultrajoiner()`, `intel_crtc_is_joiner_primary()`, `intel_crtc_is_joiner_secondary()`, `intel_crtc_num_joined_pipes()`, and `intel_primary_crtc()`.
- Link timing helpers include `intel_link_compute_m_n()`, `intel_set_m_n()`, `intel_cpu_transcoder_set_m1_n1()`, `intel_cpu_transcoder_set_m2_n2()`, and matching readback helpers.
- Output discovery and static capability helpers include `intel_setup_outputs()`, `intel_mode_valid()`, `intel_cpu_transcoder_mode_valid()`, `intel_mode_valid_max_plane_size()`, `intel_encoder_possible_crtcs()`, and `intel_encoder_possible_clones()`.

## Control Flow
- Atomic validation starts in `intel_atomic_check()`. It rejects access when display driver access is unavailable, normalizes async-flip and mode-change state, pulls in affected CRTCs/connectors/planes for joiner, FDI, MST, tunnel, and modeset dependencies, computes display configuration, performs per-CRTC checks, and dumps failed CRTC state when validation fails.
- Full modeset configuration is built in `intel_atomic_check_config_and_link()`. It initializes link bandwidth limits, calls `intel_atomic_check_config()`, computes each active pipe through `intel_modeset_pipe_config()`, then runs bandwidth checking and retries if link bpp limits need tightening.
- `intel_modeset_pipe_config()` initializes the CRTC state defaults, clamps pipe bpp against connector EDID and requested max bpc, derives output types, lets each encoder run `compute_config()`, calculates default port clock, computes PLL/pipe/source/pixel-rate/FDR/VRR values, and decides dithering. `intel_modeset_pipe_config_late()` gives encoders a second late adjustment hook.
- Fastset decisions are made by `intel_crtc_check_fastset()`. It compares old and new pipe configurations with `intel_pipe_config_compare()`, allows limited M/N or LRR timing updates, and otherwise forces a full modeset by marking `mode_changed`.
- Commit starts in `intel_atomic_commit()`. It prepares planes, sets up DRM and global commit tracking, swaps state, tracks frontbuffers, and either queues work to the modeset/flip workqueue or runs `intel_atomic_commit_tail()` synchronously.
- `intel_atomic_commit_tail()` is the main hardware programming sequence. It prepares DSB/flip queue state, waits on fences and dependency commits, disables DC states, acquires per-CRTC power domains, disables old modesets, updates CDCLK/SAGV/DBUF/PM demand state, enables new modesets, waits for flip completion, optimizes watermarks, verifies CRTC state, checks underruns, signals hardware-done, releases runtime power, and defers cleanup to `intel_atomic_cleanup_work()`.
- CRTC enable is platform-dispatched through `display->funcs.display->crtc_enable`. The older i9xx/VLV paths program pipe config, PLLs, panel fitters, color, watermarks, transcoders, vblank, and encoders directly. The HSW/DDI path handles DMC pipe state, DPLL, DSC, joiners, pipe source, pipe misc, scalers, color, linetime watermarks, chicken bits, encoders, and platform workarounds.
- CRTC disable is similarly platform-dispatched. It disables encoders, vblank, transcoders, panel fitters, PLLs, power/DMC state, and underrun reporting in generation-specific order.
- Output setup in `intel_setup_outputs()` probes and initializes CRT, LVDS, DVO, SDVO, HDMI, DP, DSI, and DDI paths based on display generation, VBT data, strap bits, and port detect registers, then fills `possible_crtcs` and `possible_clones`.

## Dependencies
- DRM atomic, modeset, damage, EDID, fourcc, rect, vblank, and DP helper APIs provide the userspace-facing display framework and helper primitives.
- Linux kernel facilities used directly include DMA fence waiting, I2C types, input/kernel/module/slab support, string helpers, bit operations, workqueues, completions, and memory allocation.
- The file depends heavily on i915 display headers for platform predicates, register definitions, power management, PLLs, watermarks, color, planes, encoders, DP/HDMI/DSI/LVDS/SDVO/DVO/CRT setup, DSC, PSR, FBC, VRR, DMC, DSB, DBUF, SAGV, PCH, panel fitters, hotplug, and mode verification.
- Hardware programming is performed through i915 display register helpers such as `intel_de_read()`, `intel_de_write()`, `intel_de_rmw()`, and posting reads.
- Encoder integration assumes function pointers supplied by individual encoder implementations, including `compute_config`, `compute_config_late`, `pre_pll_enable`, `pre_enable`, `enable`, `disable`, `post_disable`, `post_pll_disable`, `update_pipe`, `get_config`, and audio hooks.

## Integration Points
- DRM core calls `intel_atomic_check()` and `intel_atomic_commit()` through the i915 mode config hooks.
- Encoder modules feed this file through connector state, `best_encoder`, encoder masks, and encoder callback tables.
- Plane code integrates through `intel_plane_add_affected()`, `intel_crtc_planes_update_noarm()`, `intel_crtc_planes_update_arm()`, plane visibility masks, async flip checks, and framebuffer/frontbuffer tracking.
- Power management integrates through runtime PM wakerefs, `POWER_DOMAIN_DC_OFF`, per-CRTC power-domain masks, DMC pipe enable/disable, PSR notifications, FBC updates, and delayed DC-state release.
- Clock and bandwidth integration includes DPLL state, CDCLK state, link bandwidth limits, DP tunnel bandwidth, MST topology state, FDI configuration, and pipe M/N values.
- Display quality and timing features are coordinated here: watermarks, DBUF/DDB allocation, SAGV, CASF, color LUT/CSC, HDR pipe misc, DSC, VRR/LRR/CMRR, PSR selective fetch, scaler programming, and panel fitter state.
- Boot and resume paths use `intel_init_display_hooks()` to select function tables and `intel_initial_commit()` to reconcile inherited BIOS state with the atomic state model.

## Risks
- The file sequences many hardware blocks with strict ordering constraints. Small ordering changes around PLLs, transcoders, planes, vblank, DDB, watermarks, PSR, DSB, or DC states can cause underruns, hangs, corrupted frames, or missed events.
- Generation-specific conditionals are dense. A fix for one platform can accidentally affect another platform with similar but not identical register semantics.
- Joiner, ultrajoiner, splitter/MSO, MST, port-sync, and DSC paths spread one logical mode over multiple pipes/transcoders. State copying or affected-CRTC tracking mistakes can leave secondary pipes stale or wrongly active.
- Fastset relies on `intel_pipe_config_compare()` exclusions and quirks. Missing a field can allow unsafe no-modeset updates; over-checking can force unnecessary full modesets.
- Async flip is intentionally narrow. It forbids modesets, joiners, inactive CRTCs, plane-set changes, and most plane attribute changes; loosening those checks without matching hardware sequencing would be risky.
- Power-domain and DC-state handling is critical. The commit path documents a concrete risk where DC5/PSR interactions can latch mixed old/new noarm and arm register values.
- Readout/compare paths are sensitive to hardware double-buffering, VRR timing generator behavior, LRR updates, inherited BIOS state, and platform quirks.
- Output setup depends on VBT, straps, and hardware detect bits that are known to be imperfect on some platforms, so probing logic has fallback and compatibility behavior that should be preserved carefully.

## Test and Build Signals
- Build coverage should compile this file with the rest of i915 display, since it references a broad set of display subsystem headers and platform hooks.
- Runtime validation signals are built into the file through `drm_WARN_ON()`, `drm_WARN()`, `drm_dbg_kms()`, failed atomic state dumps via `intel_crtc_state_dump()`, and explicit FIFO underrun checks.
- Modeset correctness is checked by `intel_modeset_verify_disabled()`, `intel_modeset_verify_crtc()`, `intel_verify_planes()`, and `intel_pipe_config_compare()` readout comparisons.
- Atomic validation failures return standard negative errors such as `-EINVAL`, `-ENOMEM`, `-EDEADLK`, `-EAGAIN`, and `-ENODEV`; successful commits reach `drm_atomic_helper_commit_hw_done()` and `intel_atomic_global_state_commit_done()`.
- Important runtime scenarios for this file include initial commit from BIOS-inherited state, blocking and nonblocking atomic commits, full modesets, fastsets, async page flips, cursor updates, joiner/ultrajoiner modes, MST and DP tunnel dependencies, VRR/LRR updates, PSR/DSB paths, color updates, DDB/watermark transitions, output probing, suspend/resume-like revalidation, and underrun recovery checks.
- Hardware test evidence should include clean KMS debug logs, no pipe/PCH FIFO underrun reports, no pipe config mismatches after commit, correct vblank/event delivery, and successful mode validation for connector-specific maximum clock and plane-size limits.
