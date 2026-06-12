# Research: sources/linux/drivers/video/fbdev/imxfb.c

## Purpose

This file implements the Freescale i.MX1/i.MX21 LCD controller framebuffer driver. It reads a single native display mode from device tree, allocates DMA-backed framebuffer memory, programs LCDC timing and pixel-format registers, manages clocks/regulator-backed LCD power, and exposes a simple fbdev interface.

## Important APIs/Data Structures

- `struct imx_fb_videomode` combines `fb_videomode`, `fsl,pcr`, optional AUS mode, and bits-per-pixel.
- `struct imxfb_rgb` stores RGB bitfields for supported display formats.
- `struct imxfb_info` stores platform device, mapped registers, three clocks, SoC type, panel type, DMA framebuffer address/size, controller register cache fields, colormap policy, mode array, and LCD regulator state.
- `imxfb_ops` provides check-var, set-par, setcolreg, and blank operations.
- `imxfb_lcd_ops` exposes contrast and power callbacks through the LCD class device.

## Control Flow

Probe parses module options, resolves OF/platform device type, allocates `fb_info`, initializes fixed/variable defaults, reads the `display` phandle, parses one native video mode plus `bits-per-pixel` and `fsl,pcr`, computes required framebuffer size, gets clocks, maps LCDC registers, allocates write-combined DMA framebuffer memory, adds the mode to the fbdev modelist, validates and applies the mode, registers an LCD device, registers the framebuffer, and enables the controller.

`imxfb_check_var()` forces the native mode, computes the pixel-clock divider from `clk_per`, sets PCR pixel-depth bits, selects TFT/CSTN/monochrome panel type, and installs RGB bitfields. `imxfb_set_par()` chooses truecolor or pseudocolor visuals, line length, palette size, and calls `imxfb_activate_var()`. `imxfb_activate_var()` writes VPW, HCR, VCR, SIZE, PCR, PWMR, LSCR1, DMACR, and LAUSCR.

Blanking and PM suspend disable clocks and the controller; unblank and resume re-enable them.

## Dependencies

The file depends on platform/OF matching, `of_get_fb_videomode`, clocks, DMA write-combined allocation, fbdev, LCD class support, bitfield helpers, and optional regulator support for `lcd`.

## Integration Points

The platform driver binds `fsl,imx1-fb` and `fsl,imx21-fb`. Device tree supplies display timings and controller-specific PCR/power-control properties. The LCD class hooks allow external users to change contrast and power. Generic fbdev provides cmap handling and memory access operations.

## Risks

The driver supports only one native mode from device tree and overwrites user-requested timing fields. Bad DT values for `fsl,pcr`, bpp, or margins can produce invalid register programming. The LCDC has no simple enable bit, so clocks must only be enabled after registers and DMA base are configured. DMA memory sizing assumes the largest configured native mode.

## Test/Build Signals

Build signals include successful compilation with OF, clk, DMA, LCD, and regulator headers. Runtime signals include probe logging "i.MX Framebuffer driver", successful DT mode parsing, registered framebuffer and LCD device, visible output after `imxfb_enable_controller()`, correct blank/suspend/resume clock behavior, and no underrun bits in `LCDC_LCDISR`.
