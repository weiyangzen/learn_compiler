# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.c

## Purpose
`rcar_du_crtc.c` implements R-Car DU CRTC creation, timing programming, atomic enable/disable/update hooks, page-flip completion, vblank interrupt handling, CMM setup, and Gen3 CRC source control.

## Important APIs/Data Structures
- Public APIs are `rcar_du_crtc_create()`, `rcar_du_crtc_finish_page_flip()`, and `rcar_du_crtc_dsysr_clr_set()`.
- Local timing helpers include `struct dpll_info`, `struct du_clk_params`, `rcar_du_dpll_divider()`, `rcar_du_escr_divider()`, and `rcar_du_crtc_set_display_timing()`.
- Atomic helpers implement `.atomic_check`, `.atomic_begin`, `.atomic_flush`, `.atomic_enable`, `.atomic_disable`, and `.mode_valid`.
- CRTC funcs differ by generation: Gen2 lacks CRC callbacks; Gen3 includes CRC source callbacks.
- IRQ handler `rcar_du_crtc_irq()` processes vblank status and page-flip completion for Gen2 paths.

## Control Flow
- Creation obtains clocks, optional external dot clock, initializes wait queues/spinlocks, selects the primary plane, initializes DRM CRTC, wires CMM properties when present, registers IRQ, and initializes CRC sources.
- Atomic check validates CMM LUT size and stores selected output routes from encoders into driver CRTC state.
- Atomic enable powers CMM, gets clocks/group, enables LVDS/DSI pixel clocks when needed, starts the CRTC, and programs CMM LUT after activation.
- Atomic begin ensures the CRTC is initialized before plane programming and begins VSP updates when VSP integration is active.
- Atomic flush updates plane priority/association, arms pending vblank events, and flushes VSP state.
- Atomic disable stops scanout, releases clocks/group, disables LVDS/DSI pixel clocks, and completes pending events.

## Dependencies
- Includes DRM atomic/CRTC/bridge/vblank helpers, clock APIs, platform IRQ APIs, and driver headers for CMM, DU, encoder, KMS, plane, registers, VSP, LVDS, and MIPI DSI.
- Uses `struct rcar_du_crtc`, `struct rcar_du_crtc_state`, `struct rcar_du_group`, and `struct rcar_du_device` from local headers.

## Integration Points
- Called by `rcar_du_kms.c` when creating one CRTC per available DU channel.
- Programs group-level routing through `rcar_du_group_set_routing()` and plane priority through group registers.
- Uses CMM APIs for gamma LUT, VSP APIs for Gen3/compositor planes, and bridge-specific LVDS/DSI clock hooks.
- Exposes vblank and CRC operations to the DRM core.

## Risks
- Timing programming has multiple clock-source paths; DPLL, LVDS/DSI dot clock, and internal clock selection must match SoC routing data.
- CMM adds horizontal timing offset and stricter mode validation; mismatched CMM masks can produce bad display timing.
- Plane association changes may require group restart and visible flicker.
- The local source contains duplicated text around an `rcar_du_escr_divider()` call and duplicated parse-source declaration text; those are build-sensitive signals to verify in this training tree.

## Test/Build Signals
- Build with and without Gen3/VSP/CMM/LVDS/DSI support validates conditional integration.
- Runtime validation includes modesets, vblank/page-flip completion, gamma LUT programming, CRC source selection on Gen3, suspend/resume, and mode validation around narrow blanking intervals.
