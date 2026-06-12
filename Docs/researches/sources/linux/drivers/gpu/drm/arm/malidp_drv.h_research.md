# Research: sources/linux/drivers/gpu/drm/arm/malidp_drv.h

## Purpose
Defines shared Mali-DP DRM driver state, extended CRTC and plane state, conversion helpers, public driver-local declarations, and common constants.

## Important APIs/Data Structures
- `struct malidp_drm` embeds `struct drm_device`, CRTC, writeback connector, config-valid wait queue/event state, core ID, and optional debug error stats.
- `struct malidp_plane` wraps a DRM plane with hardware-device and layer pointers.
- `struct malidp_plane_state` tracks rotation memory, internal format ID, plane count, and MMU prefetch mode/page size.
- `struct malidp_crtc_state` stores gamma, CTM/color adjustment, scaler config, and scaled-plane mask.
- Declares plane/CRTC init, format modifier helpers, debug error reporting, and `MALIDP_ROTATED_MASK`.

## Control Flow
The header has no direct runtime flow. It establishes the state carried between plane checks, CRTC checks, atomic commit, writeback, and hardware programming.

## Dependencies
- DRM writeback and encoder APIs.
- Linux mutex/wait/spinlock primitives.
- Hardware abstraction and constants from `malidp_hw.h`.

## Integration Points
- `malidp_drv.c`, `malidp_crtc.c`, `malidp_planes.c`, `malidp_mw.c`, and `malidp_hw.c` all share these structures.
- Container macros connect DRM objects back to Mali-DP private state.
- Debugfs-visible error stats are updated by IRQ handlers and read by the main driver.

## Risks
- Extended state fields must be duplicated/destroyed correctly by the custom atomic state hooks.
- `config_valid` magic values synchronize commit and IRQ handling; mismatches create event or commit-completion races.
- `MALIDP_ROTATED_MASK` defines shared rotation semantics used by both plane and CRTC validation.

## Test/Build Signals
- Build catches most declaration mismatches across Mali-DP translation units.
- Runtime failures from this contract usually appear as bad atomic state duplication, invalid plane programming, or stuck config-valid waits.
