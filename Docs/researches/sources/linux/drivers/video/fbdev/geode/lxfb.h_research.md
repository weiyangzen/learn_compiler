# Research: sources/linux/drivers/video/fbdev/geode/lxfb.h

## Purpose
This header defines the AMD Geode LX fbdev private data, register maps, bit definitions, output flags, MMIO accessors, and helper prototypes used by `lxfb_core.c` and `lxfb_ops.c`.

## Important APIs/data structures
- `struct lxfb_par` stores output mask, mapped GP/DC/VP register bases, PM state, saved MSRs, register snapshots, display/video palettes, display-filter coefficients, and video-processor coefficient RAM.
- `lx_get_pitch()` computes the LX framebuffer pitch aligned to 8 bytes.
- Exported helpers include `lx_set_mode()`, `lx_framebuffer_size()`, `lx_blank_display()`, `lx_set_palette_reg()`, `lx_powerdown()`, and `lx_powerup()`.
- `OUTPUT_CRT` and `OUTPUT_PANEL` are the output-selection flags consumed by mode and blanking code.
- Register enums and bit masks cover GP, DC, VP, FP, PLL, output format, pad select, and spare MSR controls.

## Control flow
The header itself only provides inline MMIO access. Its declarations determine the core flow: `lxfb_core.c` fills `lxfb_par`, chooses outputs, and calls `lx_set_mode()`; `lxfb_ops.c` uses the declared registers to disable graphics, set PLLs, program timings, save/restore state, and blank outputs.

## Dependencies
The header depends on `<linux/fb.h>` and Linux MMIO accessors available to including implementation files. Its MSR bit definitions are paired with CS5535/x86 MSR access used in `lxfb_ops.c`.

## Integration points
`struct lxfb_par` is stored in `fb_info->par`; the pseudo palette is allocated immediately after it by `lxfb_core.c`. Register accessors are shared across all LX programming paths and encode BAR layout assumptions: GP, DC, and VP bases are separately mapped by the core driver.

## Risks
Saved register arrays must remain correctly sized for the loops in `lxfb_ops.c`; changing counts or reserved registers without updating save/restore logic risks corrupting hardware state on resume. Several MSR bits are marked undocumented, so their use depends on existing hardware behavior rather than self-documenting kernel APIs.

## Test/build signals
Compilation of `lxfb_core.c` and `lxfb_ops.c` validates prototypes and register constants. Runtime mode-setting, palette programming, CRT/panel output selection, and suspend/resume exercise the header-defined accessors and save-array dimensions.
