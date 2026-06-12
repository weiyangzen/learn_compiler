# Research: sources/linux/drivers/gpu/drm/gma500/mid_bios.c

## Purpose
Discovers MID/Oaktrail platform display configuration from PCI fuse registers and the Graphics Configuration Table (GCT/VBT). It populates `drm_psb_private` fields that select LVDS versus MIPI, core clock frequency, panel timing, and platform revision.

## Important APIs/Data Structures
Public entry point is `mid_chip_setup()`. Internal packed layouts include `mid_vbt_header`, `vbt_r0`, and `vbt_r10`; GCT payload layouts come from `oaktrail.h`. Output fields include `iLVDS_enable`, `is_lvds_on`, `is_mipi_on`, `core_freq`, `platform_rev_id`, `has_gct`, and `gct_data`.

## Control Flow
`mid_chip_setup()` first reads root-complex fuse registers through PCI config indirection, then reads the GCT physical address from gfx PCI config offset `0xFC`. It maps enough memory to validate the `$GCT` signature and dispatches by revision `0x00`, `0x01`, or `0x10`, copying selected panel timing and descriptor fields. It finally reads revision ID from B0:D2:F0.

## Dependencies
Depends on PCI config access, `ioremap()`/`memcpy_fromio()`, DRM logging, `psb_drv.h`, and GCT structures in `oaktrail.h`.

## Integration Points
Called by `oaktrail_chip_setup()`. `oaktrail_lvds.c` consumes `gct_data` for fixed panel mode, while Oaktrail PLL selection uses `core_freq`.

## Risks
TODO comments explicitly note incomplete ioremap failure checking. Revision 0/1 paths trust `BootPanelIndex` and VBT size. The revision 0x10 path allocates `panel_count` entries but copies only `sizeof(*gct)` bytes from IO, which may ignore additional panel entries.

## Test/Build Signals
Runtime signals are fuse log messages, `has_gct` becoming true, and LVDS mode construction from GCT. Failure signals include "Unable to read GCT!" or unknown revision errors.
