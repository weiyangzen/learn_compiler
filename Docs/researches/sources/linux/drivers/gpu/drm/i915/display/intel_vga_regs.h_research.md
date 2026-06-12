# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vga_regs.h

## Purpose

`intel_vga_regs.h` defines MMIO register addresses and bitfields for the Intel VGA control register family. It supports the legacy VGA disable and pipe-selection logic in `intel_vga.c`.

## Important APIs/Data Structures

- Register addresses: `VGACNTRL`, `VLV_VGACNTRL`, and `CPU_VGACNTRL`.
- Primary disable bit: `VGA_DISP_DISABLE`.
- Pipe routing fields: `VGA_PIPE_SEL_MASK`, `VGA_PIPE_SEL(pipe)`, `VGA_PIPE_SEL_MASK_CHV`, and `VGA_PIPE_SEL_CHV(pipe)`.
- Legacy behavior bits include `VGA_2X_MODE`, `VGA_BORDER_ENABLE`, `VGA_PIPE_CSC_ENABLE`, palette controls, nine-dot mode disable, active/blank throttling, blink duty cycle, and blink rate masks.

## Control Flow

There is no executable flow. The implementation chooses one of the three register addresses based on platform generation and then reads or writes fields from this header. The pipe-selection masks allow readout of which pipe the legacy VGA plane was using before disable.

## Dependencies

The file depends on `intel_display_reg_defs.h` for `_MMIO()`, `REG_BIT()`, `REG_GENMASK()`, and `REG_FIELD_PREP()`. `VLV_VGACNTRL` also depends on `VLV_DISPLAY_BASE` from the display register definitions.

## Integration Points

`intel_vga.c` uses these definitions to find the right VGA control register, report the active pipe, and set `VGA_DISP_DISABLE`. Other display code can share these definitions when it needs to reason about VGA plane state or legacy palette/centering controls.

## Risks

The bit layout differs on Cherryview and pre-IVB platforms for pipe selection, so using the wrong mask reports or programs the wrong pipe. Several fields are legacy-generation-specific; writing them generically could alter palette, centering, blink, or throttling behavior unexpectedly. This header only defines masks and does not enforce platform restrictions.

## Test/Build Signals

Build verifies register helpers resolve. Runtime signals include correct VGA pipe debug output on pre-gen7 and Cherryview systems and a final `VGA_DISP_DISABLE` state after `intel_vga_disable()`.
