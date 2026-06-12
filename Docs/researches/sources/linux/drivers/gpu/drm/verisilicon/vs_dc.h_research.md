# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_dc.h

## Purpose
Defines the central Verisilicon display-controller state shared by platform probe, DRM device setup, CRTCs, bridges, and planes.

## Important APIs/Data Structures
`VSDC_MAX_OUTPUTS` is 2 and `VSDC_RESET_COUNT` is 3. `struct vs_dc` stores the MMIO regmap, core/axi/ahb clocks, per-output pixel clocks, reset controls, pointer to `struct vs_drm_dev`, and `struct vs_chip_identity`.

## Control Flow
No executable flow. It provides shared state fields populated by `vs_dc.c` and consumed by all other Verisilicon driver files.

## Dependencies
Includes Linux clock, regmap, reset, DRM device declarations, and `vs_hwdb.h`.

## Integration Points
All register programming flows through `dc->regs`. CRTC and bridge code index `pix_clk[]` and registers using output ids. DRM initialization stores `dc->drm_dev`.

## Risks
Array sizes and hardware identity must agree; display counts larger than `VSDC_MAX_OUTPUTS` are rejected in probe. Stale `drm_dev` pointers after finalize would affect IRQ/shutdown paths.

## Test/Build Signals
Compile checks shared structure availability. Runtime signals are correct initialization of all clocks/resets and safe use during IRQ, atomic, and teardown paths.
