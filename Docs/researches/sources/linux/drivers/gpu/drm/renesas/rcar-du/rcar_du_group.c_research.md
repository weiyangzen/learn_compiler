# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.c

## Purpose
`rcar_du_group.c` manages R-Car DU semi-global resources shared by one or two CRTCs: group registers, extended feature setup, pin/dot-clock routing, plane association, start/stop, restart, DPAD/VSP routing, and output routing levels.

## Important APIs/Data Structures
- Public MMIO helpers: `rcar_du_group_read()` and `rcar_du_group_write()`.
- Lifecycle/control APIs: `rcar_du_group_get()`, `rcar_du_group_put()`, `rcar_du_group_start_stop()`, `rcar_du_group_restart()`, `rcar_du_group_set_routing()`, and `rcar_du_set_dpad0_vsp1_routing()`.
- Internal setup helpers configure DEFR/DEFR2-10, pins, DEFR8 routing, DIDSR dot-clock routing, DORCR, and DPTSR.
- `struct rcar_du_group` state comes from `rcar_du_group.h` and includes use count, channel/CMM masks, DPTSR plane mask, and restart flag.

## Control Flow
- First `rcar_du_group_get()` on a group programs extended features, routing registers, CMM routing bits, dot-clock routing, plane priority defaults, and DPTSR state.
- Start/stop writes DSYSR through the first CRTC where possible or directly for sparse-channel cases.
- Restart stops and restarts a used group when plane-source or DPTSR changes require reset.
- Routing helpers update DPAD0/VSP1 path selection and output levels according to current CRTC output state.

## Dependencies
- Includes clock and MMIO headers plus `rcar_du_drv.h`, `rcar_du_group.h`, and `rcar_du_regs.h`.
- Relies on SoC generation and routing fields from `struct rcar_du_device_info`.

## Integration Points
- `rcar_du_kms.c` initializes group objects and masks.
- `rcar_du_crtc.c` acquires/releases groups, starts/stops scanout, updates routing, and restarts groups for plane association changes.
- `rcar_du_plane.c` triggers VSPD1 routing changes through `rcar_du_set_dpad0_vsp1_routing()`.

## Risks
- Groups are a driver abstraction over non-uniform hardware; sparse channel masks and generation differences need special cases.
- DPTSR updates and source routing changes can cause visible flicker because they require group restart.
- CMM routing is currently static when a CMM is present, with a TODO to bypass dynamically when unused.

## Test/Build Signals
- Build validates register definitions across generations.
- Runtime validation includes dual-CRTC groups, sparse-channel SoCs, DPAD routing changes, VSP source routing, CMM routing, and plane reassignment under atomic commits.
