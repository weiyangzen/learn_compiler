# Research: sources/linux/drivers/gpu/drm/tegra/dc.c

## Purpose

`dc.c` implements the Tegra display controller DRM CRTC and plane backend. It programs display windows, cursor state, timing registers, vblank syncpoints, interrupt handling, display-controller runtime power, and SoC-specific capability tables for legacy DC and nvdisplay generations.

## Important APIs and Data Structures

- Public functions exported through `dc.h`: `tegra_dc_has_output()`, `tegra_dc_commit()`, `tegra_dc_state_setup_clock()`, and `tegra_crtc_atomic_post_commit()`.
- `struct tegra_dc` is the per-controller object, embedding a `host1x_client`, `drm_crtc`, MMIO base, IRQ, clock/reset resources, RGB output pointer, stats, SoC info, and OPP state.
- `struct tegra_dc_state` extends `drm_crtc_state` with clock parent, pixel clock, divider, and pending plane activation bits.
- Plane handling depends on `struct tegra_plane` and `struct tegra_plane_state` from `plane.h`, while local `struct tegra_dc_window` describes the fully derived register programming for one hardware window.
- `struct tegra_dc_soc_info` and `struct tegra_windowgroup_soc` describe per-SoC feature flags, supported formats, modifiers, pitch alignment, window-group routing, powergate behavior, bandwidth quirks, and nvdisplay differences.
- DRM hooks are registered through plane helper funcs, cursor helper funcs, `tegra_crtc_funcs`, and `tegra_crtc_helper_funcs`.

## Control Flow

Platform probe (`tegra_dc_probe`) sets DMA mask, allocates `struct tegra_dc`, parses the head number, handles Tegra20 coupled PM, gets clock/reset/MMIO/IRQ resources, powers older partitions off, initializes OPP data, probes RGB output, enables runtime PM, and registers as a host1x client. Host1x initialization (`tegra_dc_init`) releases the reserved vblank syncpoint, skips unusable nvdisplay heads without window groups, attaches IOMMU, creates primary/overlay/cursor planes, initializes the CRTC, initializes RGB output, requests the IRQ, and inherits DMA parameters from the host.

Atomic plane check derives format/swap state, legacy blending state, framebuffer tiling, reflection, UV pitch restrictions, and interconnect bandwidth state. Atomic plane update converts the DRM plane state into `tegra_dc_window`, including fixed-point source coordinates, IOVA bases, pitches, tiling, format, and reflection, then `tegra_dc_setup_window()` writes color depth, address, stride, scaling DDA, filtering, CSC, tiling, and blending registers. Cursor updates use a separate path because hardware cursor registers are not regular window registers, and async cursor updates arm only the relevant activation bits.

CRTC atomic enable programs clocks, resumes host1x runtime state, configures vblank syncpoint output, initializes interrupt polarity/masks, sets background/border color, programs pixel clock divider and display timings, enables continuous display mode and power-control bits, commits the double/triple buffered register state, and enables DRM vblank. Atomic disable stops the controller if needed, clears RGB-related power bits, resets statistics, sends any pending event, suspends the host1x client, and clears OPP performance state. Atomic begin raises interconnect bandwidth before arming new state, flush writes update/activation bits, and post-commit permits bandwidth reduction after the frame boundary.

The IRQ handler acknowledges DC interrupt status, updates frame/vblank/underflow/overflow counters, calls `drm_crtc_handle_vblank()` on vblank, and rate-limits nvdisplay head underflow messages.

## Dependencies

This file depends on Linux clock, reset, PM runtime, generic power domains, OPP, interconnect, Tegra PMC/powergate, host1x syncpoints, IOMMU, and DRM atomic/vblank/debugfs helpers. Local dependencies are `dc.h`, `drm.h`, `gem.h`, `hub.h`, and `plane.h`; it also calls output-specific RGB helpers declared in `dc.h` and core allocation/IOMMU helpers declared in `drm.h`.

## Integration Points

- Registered as `tegra_dc_driver`, matched by Tegra20 through Tegra194 DC compatibles.
- Host1x lifecycle hooks (`dc_client_ops`) connect it to the aggregate Tegra DRM device created in `drm.c`.
- The CRTC feeds display outputs such as RGB, HDMI/SOR, and DSI through shared DRM encoder/connector state.
- `tegra_dc_state_setup_clock()` is used by output encoders, notably DSI, to validate and stage clock-parent/divider settings for atomic commit.
- `tegra_crtc_atomic_post_commit()` is called by the core Tegra atomic commit tail in `drm.c` after vblank wait/cleanup.
- Interconnect votes are set per plane and per vertical-filter path to keep memory bandwidth aligned with active scanout requirements.

## Risks

- Register sequencing is highly hardware-specific; changing update/act-request order can break double/triple-buffered latch behavior or vblank event timing.
- Bandwidth calculations assume legacy controllers have at most three regular planes; nvdisplay is explicitly excluded because shared windows violate that model.
- Legacy blending and format emulation paths are sensitive to zpos, alpha, and overlap assumptions.
- `tegra_dc_parse_dt()` can infer head number from device-tree ordering if `nvidia,head` is absent, which is fragile on malformed or reordered DTs.
- Runtime PM and powergate operations have SoC-specific coupling; Tegra20 DC1 depends on DC0 reset state.
- Some cleanup paths call `drm_plane_cleanup()` on created planes but rely on DRM/device-managed teardown elsewhere; error-path changes need careful ownership review.

## Test and Build Signals

Build coverage comes from `CONFIG_DRM_TEGRA` and SoC-specific OF matches; debugfs register/stat/CRC files are available under DRM debugfs when enabled. Runtime signals include vblank interrupts, frame/underflow/overflow counters, debug messages on idle timeouts, OPP lookup failures, power-domain performance-state errors, IRQ request failures, and atomic-check failures for unsupported tiling, UV pitches, cursor sizes, or clock parent selection.
