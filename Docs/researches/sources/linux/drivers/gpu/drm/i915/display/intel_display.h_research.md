# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display.h

## Purpose
This header is the broad public contract for i915 display modesetting helpers. It exposes display iteration macros, stable display naming helpers, PHY/TC-port enums, atomic check/commit entry points, pipe/transcoder control helpers, M/N link programming helpers, joiner helpers, power-domain helpers, and display state warning infrastructure.

## Important APIs/Data Structures
- Naming and classification helpers: `pipe_name()`, `transcoder_name()`, `transcoder_is_dsi()`, `plane_name()`, `port_name()`, `port_identifier()`, and `phy_name()`.
- Type-C and PHY enums: `enum tc_port`, `enum phy`, and `enum phy_fia`.
- Iteration macros over pipes, transcoders, planes, CRTCs, encoders, connectors, ports, PHYs, and old/new atomic state.
- Atomic/modeset APIs: `intel_atomic_check()`, `intel_atomic_commit()`, `intel_modeset_pipes_in_mask_early()`, `intel_modeset_all_pipes_late()`, and `intel_modeset_commit_pipes()`.
- Link and pipe helpers: `intel_link_compute_m_n()`, `intel_set_m_n()`, `intel_get_m_n()`, `intel_crtc_dotclock()`, `intel_cpu_transcoder_*m*_n*()`, and pipe/transcoder enable/disable declarations.
- Joiner helpers: `intel_crtc_joined_pipe_mask()`, primary/secondary/bigjoiner/ultrajoiner predicates, and joined-pipe iteration macros.
- Diagnostic macro: `INTEL_DISPLAY_STATE_WARN()`.

## Control Flow
The header defines no standalone runtime flow, but it shapes most display control flow by providing the iteration primitives used by modeset, plane, connector, and IRQ code. Atomic state loops convert DRM base objects to Intel-specific objects while filtering null entries. Modeset disable and enable ordering is encoded through `for_each_pipe_crtc_modeset_disable()` and `for_each_pipe_crtc_modeset_enable()`, using primary and secondary pipe masks to drive joiner-aware pipe sequencing.

## Dependencies
- DRM utility declarations from `<drm/drm_util.h>`.
- i915 register type definitions from `i915_reg_defs.h`.
- shared enum limits from `intel_display_limits.h`.
- Forward declarations for DRM objects and Intel display object types implemented elsewhere in the display stack.

## Integration Points
- Consumed by display core implementation files, plane/CRTC/encoder modules, debugfs, IRQ handling, and platform/device setup.
- The iteration macros depend on `to_intel_display()`, `DISPLAY_RUNTIME_INFO()`, `intel_atomic_get_*_crtc_state()`, and DRM mode-config lists supplied by surrounding i915 display code.
- The declared hooks are implemented across lower-level display modules and are used by `intel_display_driver.c` during staged probe, suspend, resume, and teardown.

## Risks
- This is a high fan-out header; macro mistakes affect many call sites and can introduce ordering bugs that are hard to localize.
- Several macros evaluate arguments multiple times or rely on side effects in `for_each_if()`, so callers must pass simple lvalues.
- Enum ordering assumptions are inherited from `intel_display_limits.h`; changing pipe/transcoder enum values would break register-offset and mask logic.
- A duplicated `for_each_intel_crtc_reverse` macro line is visible in the source and would be a build/maintenance red flag if not intentionally introduced by the subset snapshot.

## Test/Build Signals
- Build coverage should catch macro syntax issues because this header is included broadly by display implementation files.
- Runtime validation relies on modeset state checks and `INTEL_DISPLAY_STATE_WARN()`.
- Joiner and atomic-state iterator behavior is best exercised through DRM atomic modeset tests, multi-pipe display configurations, and i915 display selftests/CI.
