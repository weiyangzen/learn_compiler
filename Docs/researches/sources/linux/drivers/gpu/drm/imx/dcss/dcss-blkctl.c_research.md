# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-blkctl.c

## Purpose
This file implements DCSS block control setup, selecting display clock source and releasing internal block resets.

## Important APIs/Data Structures
- `struct dcss_blkctl`: links the DCSS device and mapped block-control registers.
- `dcss_blkctl_init()` allocates state, maps the block-control region, stores it in `dcss_dev`, and applies configuration.
- `dcss_blkctl_cfg()` writes `CONTROL0` based on HDMI versus non-HDMI output and sets reset-release bits.

## Control Flow
Device creation calls init with the SoC-specific block-control base. Init maps registers and calls config. Resume paths call `dcss_blkctl_cfg()` again after clocks are enabled.

## Dependencies
- Linux device, OF, and managed allocation/MMIO helpers.
- `dcss-dev.h` register access helpers and `struct dcss_dev`.

## Integration Points
- `dcss-dev.c` initializes this as the first DCSS submodule and reconfigures it on resume.
- Output type is passed from `dcss-drv.c` via `dcss_dev_create()`.

## Risks
- Clock-source selection is binary on `hdmi_output`; unsupported output routing would need more options.
- Reset bits are written without readback verification.
- Incorrect type-data offsets map the wrong register block.

## Test/Build Signals
- Init fails with `-ENOMEM` if allocation or ioremap fails.
- Runtime resume/display bring-up validates clocks and reset release.
