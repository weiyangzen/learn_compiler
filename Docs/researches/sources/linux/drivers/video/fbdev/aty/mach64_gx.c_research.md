# Research: sources/linux/drivers/video/fbdev/aty/mach64_gx.c

## Purpose

`mach64_gx.c` provides DAC and clock-chip support for older/non-integrated Mach64 GX/CX-style hardware and related external RAMDAC/PLL combinations. It supplies operation tables that translate requested pixel clocks and pixel formats into external clock/DAC programming sequences.

## Important APIs and Data Structures

- Helper routines `aty_dac_waste4()` and `aty_StrobeClock()` implement DAC index settling and clock strobing sequences.
- IBM RGB514 support includes `aty_st_514()`, `aty_set_dac_514()`, `aty_var_to_pll_514()`, `aty_pll_514_to_var()`, `aty_set_pll_514()`, and operation tables `aty_dac_ibm514`/`aty_pll_ibm514`.
- ATI 68860-B and AT&T 21C498 support is exposed through `aty_dac_ati68860b` and `aty_dac_att21c498`.
- ATI 18818/ICS2595, STG1703, Chrontel 8398, and AT&T 20C408 clock support each has `var_to_pll`, `pll_to_var`, and `set_pll` routines with corresponding `aty_pll_*` operation tables.
- `aty_dac_unsupported` and `aty_pll_unsupported` provide fallback operation tables that mostly preserve basic bus/DAC setup or no-op PLL behavior.

## Control Flow

- DAC setup routines choose register values from requested bpp and acceleration state, then program DAC control/data registers and common bus/DAC control defaults.
- IBM RGB514 pixel-clock conversion uses a fixed lookup table of pixel-clock limits and preselected divider values rather than a full search.
- ATI 18818/ICS2595 conversion normalizes the requested frequency into the supported VCO range, derives program bits, adds stop bits, and serially shifts the programming word through `CLOCK_CNTL`.
- STG1703, Chrontel 8398, and AT&T 20C408 conversions search or derive divider fields within hardware-specific limits, store the result in the shared ICS-style PLL union fields, then use each chip's DAC register protocol to commit the programming word.
- Clock programming generally forces external display enable while programming, emits the chip-specific sequence, clears DAC counters when required, and restores the prior display-enable byte.

## Dependencies

- Uses Mach64 register definitions, ATI fbdev MMIO helpers, and feature/pixel mode values supplied by the local driver environment.
- Consumes `fb_info` for framebuffer memory size, requested bpp, and `info->par`; consumes `union aty_pll` variants for IBM514 and ICS-style clock state.
- Relies on delay functions (`udelay`, `mdelay`) for external DAC/clock setup timing.
- Selected by `atyfb_base.c` for non-integrated GX-family devices, with some DAC/clock choices gated by platform configuration.

## Integration Points

- The base driver assigns these operation tables to `par->dac_ops` and `par->pll_ops` during Mach64 GX initialization.
- `atyfb_check_var()` and `atyfb_set_par()` call the selected `var_to_pll`, `pll_to_var`, `set_dac`, and `set_pll` functions when validating or programming modes.
- The fallback unsupported operation tables allow the base driver to keep a consistent mode-setting path even when exact external chips are not implemented.

## Risks

- Several conversions use legacy fixed constants, comments, or approximate formulas; the IBM RGB514 path explicitly notes that it should use real calculations.
- External clock chips require precise serial/indexed programming sequences and delays. Incorrect strobe order can leave the pixel clock unstable.
- Bpp-to-DAC mappings differ by RAMDAC; unsupported or unusual pixel formats can silently program default or approximate modes.
- The unsupported fallback may make hardware appear partially usable while not actually programming a valid pixel clock.
- Many operation-table selections are platform-conditional, so compile-time coverage can hide unbuilt paths.

## Test and Build Signals

- Build coverage requires `CONFIG_FB_ATY_GX` and, for some DAC choices, Atari-specific paths.
- Runtime validation should include mode setting on IBM RGB514 and other supported RAMDAC/clock combinations where hardware is available.
- Pixel-clock tests should cover low, mid, and high requested clocks around each chip's min/max and post-divider boundaries.
- Visual smoke tests should cover 8/15/16/24/32-bpp DAC formats, acceleration on/off DAC programming, and repeated mode switches to detect clock-programming instability.
