# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dispc.h

## Purpose
This header defines the DISPC register map used by the omapdrm DSS DISPC implementation. It provides common register offsets, overlay register composition macros, the scaler coefficient structure, the scaler coefficient lookup prototype, and static inline helpers that translate OMAP display channels and planes into register offsets.

## Important APIs/Data Structures
- Common register defines cover controller-wide registers such as revision, sysconfig/status, IRQ status/enable, control/config, global alpha, LCD2/LCD3 control/config, global buffer, divisor, gamma tables, standby, and global MFLAG attributes.
- `DISPC_OVL_*()` macros compose overlay register addresses from `DISPC_OVL_BASE(plane)` and plane-specific offset helpers for base addresses, position, size, attributes, FIFO state, increments, scaler FIR registers, UV plane registers, CSC coefficients, preload, and MFLAG thresholds.
- `struct dispc_coef` stores one scaler coefficient phase with packed horizontal and vertical coefficient components used by `dispc.c` when writing FIR coefficient registers.
- `dispc_ovl_get_scale_coef(int inc, int five_taps)` is declared for the table lookup implemented in `dispc_coefs.c`.
- Channel helpers such as `DISPC_DEFAULT_COLOR()`, `DISPC_TIMING_H()`, `DISPC_POL_FREQ()`, `DISPC_DIVISORo()`, `DISPC_SIZE_MGR()`, and CPR/data-cycle helpers return manager-specific register offsets.
- Plane helpers such as `DISPC_OVL_BASE()`, `DISPC_BA0_OFFSET()`, `DISPC_FIR_OFFSET()`, `DISPC_FIR_COEF_H_OFFSET()`, `DISPC_FIR_COEF_V2_OFFSET()`, and `DISPC_MFLAG_THRESHOLD_OFFSET()` encode the non-uniform overlay register layout.

## Control Flow
The header is mostly declarative. DISPC code calls a macro such as `DISPC_OVL_FIR_COEF_H(plane, i)`, which expands through `DISPC_OVL_BASE(plane)` plus the matching offset helper. Each helper switches on `enum omap_channel` or `enum omap_plane_id` and returns the hard-coded offset for that channel or plane. Unsupported channel/plane combinations call `BUG()` and return zero only to satisfy control-flow requirements.

## Dependencies
The helpers depend on channel and plane enums from the OMAP DSS headers included before or alongside this file. They also depend on kernel `BUG()` availability and fixed-width integer types. `struct dispc_coef` is shared with `dispc_coefs.c` and `dispc.c`; the coefficient field order must match the packing logic in `dispc_ovl_set_scale_coef()`.

## Integration Points
`dispc.c` uses this header for all raw register addresses and for save/restore, dump, manager, overlay, FIFO, scaler, gamma, and MFLAG programming. `dispc_coefs.c` uses the shared `struct dispc_coef` definition and provides the declared lookup routine. Because the address helpers encode the hardware layout differences for GFX, video planes, and writeback, this header is the central contract between logical DSS planes/channels and MMIO offsets.

## Risks
The switch helpers are intentionally strict; passing an invalid plane or using a GFX-only helper on a video plane, or vice versa, can trigger `BUG()`. Many offsets differ for `VIDEO3` and writeback compared with GFX/VIDEO1/VIDEO2, so copy-paste changes can silently corrupt unrelated registers. The macros do not validate coefficient indices, so callers must keep FIR and CSC loop bounds consistent with hardware register ranges. Any enum renumbering in the wider DSS headers must preserve the assumptions in shift tables and helper switches in `dispc.c`.

## Test/Build Signals
Build signals include successful compilation of `dispc.c` and `dispc_coefs.c` with all channel/plane enums visible. Runtime signals include correct debugfs register dump addresses for all supported managers and overlays, successful context save/restore over all register groups, correct programming of VIDEO3 and writeback registers on OMAP4/5-class hardware, and absence of `BUG()` reports from unsupported helper combinations.
