# Research: sources/linux/drivers/video/fbdev/geode/gxfb.h

## Purpose
This header defines the private state, exported helper prototypes, register indices, bit masks, and MMIO accessors for the AMD Geode GX fbdev driver family.

## Important APIs/data structures
- `struct gxfb_par` stores output selection, mapped register bases for display/video/graphics processors, suspend state, saved MSRs, saved register arrays, and a saved display-controller palette.
- Register count macros (`GP_REG_COUNT`, `DC_REG_COUNT`, `VP_REG_COUNT`, `FP_REG_COUNT`, `DC_PAL_COUNT`) size the save/restore arrays used by power management.
- Exported functions include `gx_frame_buffer_size()`, `gx_line_delta()`, `gx_set_mode()`, `gx_set_hw_palette_reg()`, `gx_set_dclk_frequency()`, `gx_configure_display()`, `gx_blank_display()`, `gx_powerdown()`, and `gx_powerup()`.
- `enum gp_registers`, `enum dc_registers`, `enum vp_registers`, and `enum fp_registers` provide typed offsets for major hardware blocks.
- Inline helpers `read_gp/write_gp`, `read_dc/write_dc`, `read_vp/write_vp`, and `read_fp/write_fp` centralize register addressing.

## Control flow
This file has no executable control flow beyond inline register access. It shapes how `gxfb_core.c`, `video_gx.c`, and `suspend_gx.c` address the hardware: core code maps BARs into `gxfb_par`, mode/blank code uses the bit definitions to program display state, and suspend code sizes and restores the arrays declared here.

## Dependencies
The header depends on Linux I/O primitives from `<linux/io.h>` and fbdev-facing prototypes using `struct fb_info`. MSR constants are documented as extensions to definitions in `<linux/cs5535.h>`, which users include from the implementation files.

## Integration points
`gxfb_core.c` allocates this structure as `info->par`; `video_gx.c` consumes the register definitions for clock/output programming; `suspend_gx.c` consumes the save arrays and MSR fields for PM. The register accessors are the integration boundary between generic fbdev callbacks and Geode GX MMIO/MSR programming.

## Risks
The VP and FP registers are declared as 64-bit save slots, while comments state only lower 32-bit values are practically used. Any new restore path must preserve the reserved-register exclusions in the implementation files. The `PREDIV2` macro aliases the same bit as `POSTDIV3`, which is suspicious and should be treated carefully before reuse.

## Test/build signals
Successful builds of the GX driver prove that all register identifiers and helper prototypes match their implementation files. Runtime PM and mode-setting tests are the primary signal that the register counts and inline offsets remain aligned with the hardware programming code.
