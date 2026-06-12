# Research: sources/linux/drivers/gpu/drm/i915/display/intel_psr.c

## Purpose

`intel_psr.c` implements Intel display support for Panel Self Refresh (PSR1), PSR2 selective update, Panel Replay, and Panel Replay selective update. It handles sink capability discovery, atomic-state eligibility checks, source/sink enable and disable sequencing, frontbuffer invalidation and flush integration, selective-fetch damage programming, interrupt/error handling, power-state workarounds, and debugfs reporting/control.

## Important APIs/data structures

- Public entry points include `intel_psr_init_dpcd()`, `intel_psr_init()`, `intel_psr_compute_config()`, `intel_psr_compute_config_late()`, `intel_psr_pre_plane_update()`, `intel_psr_post_plane_update()`, `intel_psr_disable()`, `intel_psr_invalidate()`, `intel_psr_flush()`, `intel_psr_irq_handler()`, `intel_psr_short_pulse()`, `intel_psr2_sel_fetch_update()`, and debugfs helpers.
- Runtime state is stored in `struct intel_dp::psr`, including `enabled`, `active`, `panel_replay_enabled`, `sel_update_enabled`, `psr2_sel_fetch_enabled`, `busy_frontbuffer_bits`, `sink_not_reliable`, `link_ok`, `transcoder`, `pipe`, ALPM wake-line values, and work items.
- Atomic decisions are written into `struct intel_crtc_state` fields such as `has_psr`, `has_panel_replay`, `has_sel_update`, `enable_psr2_sel_fetch`, `enable_psr2_su_region_et`, `psr2_su_area`, `psr2_man_track_ctl`, `pipe_srcsz_early_tpt`, `entry_setup_frames`, and ALPM timing state.
- DPCD capability caches in `struct intel_connector::dp.psr_caps` and `panel_replay_caps` determine sink support, selective update support, granularity, DSC compatibility, and early transport capability.
- Register programming uses PSR register macros from `intel_psr_regs.h` and generic display accessors such as `intel_de_read()`, `intel_de_write()`, `intel_de_rmw()`, DSB variants, and firmware-safe writes.

## Control flow

Capability setup starts in `intel_psr_init()` and `intel_psr_init_dpcd()`. The first sets source-side support and initializes locks/work items, while the second reads PSR and Panel Replay DPCD blocks, applies DPCD quirks, records sink support, computes selective-update granularity, and detects Panel Replay DSC behavior.

Atomic mode computation flows through `intel_psr_compute_config()`. It rejects global disable, unreliable sinks, interlaced modes, joiner pipes, and then tries Panel Replay first. If Panel Replay is unavailable, `_psr_compute_config()` validates PSR setup timing. `intel_sel_update_config_valid()` then optionally upgrades the mode to PSR2 or Panel Replay selective update after checking feature flags, platform restrictions, DSC, VRR, CRC, ALPM wake timing, hblank/vblank fit, and sink granularity.

Enable sequencing is split across atomic hooks. `intel_psr_pre_plane_update()` disables active PSR when a modeset, M/N update, LRR update, mode change between PSR variants, early-transport change, inactive planes, or selected workarounds require it. `intel_psr_post_plane_update()` enables PSR if the final state still permits it. `intel_psr_enable_locked()` copies computed CRTC state into `intel_dp->psr`, programs sink-side DPCD/ALPM, programs source registers, marks the link OK, and calls `intel_psr_activate()`.

Runtime invalidation is driven by software frontbuffer tracking. `intel_psr_invalidate()` marks relevant frontbuffer bits busy and exits PSR or forces full-frame selective-fetch updates. `intel_psr_flush()` clears busy bits, handles flip/cursor exceptions, drives DC3CO behavior, triggers force updates, and schedules reactivation work when safe.

Selective fetch is computed in `intel_psr2_sel_fetch_update()`. It merges plane damage into a pipe-level SU rectangle, falls back to full update for unsupported pipe/plane states, aligns the region to sink/DSC granularity, extends it for early-transport cursor coverage, writes per-plane selective fetch areas, and computes `PSR2_MAN_TRK_CTL` plus early transport source-size values.

Error and status handling comes from PSR IIR interrupts and DP short-pulse status reads. AUX/CRC/storage/capability errors disable PSR and mark the sink unreliable. Debugfs paths expose source/sink status, performance counters, selective fetch status, and a debug mask that can force a fastset.

## Dependencies

- DRM atomic helpers, damage helpers, debugfs, print, and vblank APIs.
- i915 display modules for ALPM, atomic state, DP AUX/DPCD, display register IO, DSB, DMC, frontbuffer tracking, HDMI infoframes, quirks, SNPS PHY, VDSC, VRR, and platform/workaround checks.
- Register definitions from `intel_psr_regs.h`, cursor/display/chicken register headers, and DP DPCD constants from the DRM DP headers used through included display headers.

## Integration points

- Atomic modeset and fastset paths call compute, pre-update, post-update, wait-for-idle, and selective-fetch functions.
- Frontbuffer tracking calls `intel_psr_invalidate()` and `intel_psr_flush()` for rendering lifecycle events.
- DP AUX and HPD short-pulse paths use DPCD status/error checks to keep unreliable sinks disabled.
- Power management integrates through ALPM, DC3CO, DC5/DC6 notification, DMC package-C blocking, SNPS PHY power updates, and vblank notification hooks.
- Debugfs registers global and per-connector PSR status/control files.

## Risks

- The file contains many platform- and stepping-specific workarounds; changing conditions can regress one generation while fixing another.
- PSR state is protected by `intel_dp->psr.lock`, but workqueues, interrupts, atomic commits, and frontbuffer callbacks interact asynchronously.
- Selective fetch correctness depends on damage rectangles, plane visibility, cursor handling, DSC slice alignment, and sink granularity; bad rectangles can cause stale panel content.
- DPCD or sink error handling is intentionally conservative and can permanently disable PSR for the current session when a sink becomes unreliable.
- ALPM and guardband timing checks are split between early and late compute, so a late disable must keep state internally consistent.

## Test/build signals

- Build coverage should compile i915 display with PSR, ALPM, VDSC, debugfs, and platform workaround code enabled.
- Runtime validation needs eDP and DP Panel Replay panels across PSR1, PSR2 selective fetch, Panel Replay, DSC, ALPM, and early transport cases.
- Useful signals include `i915_psr_status`, `i915_psr_sink_status`, `i915_edp_psr_status`, PSR interrupt logs, short-pulse error logs, frontbuffer damage behavior, CRC enable/disable behavior, suspend/resume, and modesets between PSR variants.
