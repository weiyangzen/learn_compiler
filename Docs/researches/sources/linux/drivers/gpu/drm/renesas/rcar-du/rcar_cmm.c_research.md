# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.c

## Purpose
`rcar_cmm.c` implements the Renesas R-Car Color Management Module platform driver. For this subset it supports enabling/disabling the CMM block and programming a 256-entry 1D LUT used by DU CRTC color management.

## Important APIs/Data Structures
- `struct rcar_cmm` stores MMIO base and LUT enabled state.
- Exported APIs: `rcar_cmm_init()`, `rcar_cmm_enable()`, `rcar_cmm_disable()`, and `rcar_cmm_setup()`.
- `rcar_cmm_lut_write()` converts DRM 16-bit LUT entries to 8-bit hardware RGB components with `drm_color_lut_extract()`.
- Platform-driver entry points are `rcar_cmm_probe()` and `rcar_cmm_remove()`.

## Control Flow
- Probe allocates driver data, maps MMIO resource 0, stores the pointer with `platform_set_drvdata()`, and enables runtime PM.
- DU calls `rcar_cmm_init()` to verify the CMM device has probed, then `rcar_cmm_enable()` before register access.
- `rcar_cmm_setup()` disables the LUT when no table is provided; otherwise it enables the LUT if needed and writes all `CM2_LUT_SIZE` entries.
- Disable clears LUT control, resets local enabled state, and releases runtime PM.

## Dependencies
- Includes Linux MMIO, module, OF, platform, and runtime PM headers plus `drm_color_mgmt.h`.
- Uses compatible strings `renesas,rcar-gen3-cmm` and `renesas,rcar-gen2-cmm`.
- Exports symbols for use by the DU driver or stubs from `rcar_cmm.h` when disabled.

## Integration Points
- `rcar_du_kms.c` discovers CMM devices through `renesas,cmms` phandles and creates device links.
- `rcar_du_crtc.c` validates gamma LUT size, enables/disables CMM around CRTC start/stop, and calls `rcar_cmm_setup()`.
- Group setup uses CMM masks to route DU output through CMM.

## Risks
- The file notes lack of LUT double-buffering; updating LUT entries during active scanout can affect a displayed frame.
- Enable/disable calls are explicitly not reference-counted, so mismatched calls can corrupt runtime PM state.
- `rcar_cmm_init()` returns `-EPROBE_DEFER` when probe has not run, making probe ordering significant.

## Test/Build Signals
- Build with `CONFIG_DRM_RCAR_CMM` validates exported APIs and platform driver registration.
- Runtime signals include successful CMM phandle initialization, gamma LUT updates of exactly 256 entries, and correct suspend/resume ordering through device links.
