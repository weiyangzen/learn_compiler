# Research: sources/linux/drivers/video/fbdev/aty/mach64_ct.c

## Purpose

`mach64_ct.c` provides RAMDAC and PLL operation support for integrated Mach64 CT/VT/GT/LT-family chips. Its main responsibility is converting fbdev pixel-clock requests and memory clock policy into CT-family PLL register values, programming those registers safely, calculating display FIFO DSP values for newer chips, and exposing the resulting operation tables to the base driver.

## Important APIs and Data Structures

- `aty_ld_pll_ct()` and `aty_st_pll_ct()` read/write indexed CT PLL registers through `CLOCK_CNTL_ADDR` and `CLOCK_CNTL_DATA`.
- `aty_postdividers[]` maps encoded post-divider values to real divisors.
- `aty_dsp_gt()` computes `dsp_config` and `dsp_on_off` for GTB-DSP chips using memory clock, pixel clock, bpp, FIFO size, latency, and memory timing inputs.
- `aty_valid_pll_ct()` validates a requested pixel clock and fills CT VCLK divider fields.
- `aty_set_pll_ct()` programs VCLK control, post dividers, feedback dividers, generator control, and DSP registers.
- `aty_get_pll_ct()`, `aty_init_pll_ct()`, and `aty_resume_pll_ct()` preserve, initialize, and restore PLL state.
- `aty_dac_ct` is a minimal DAC operation table, while `aty_pll_ct` provides `var_to_pll`, `pll_to_var`, `set_pll`, `get_pll`, `init_pll`, and `resume_pll`.

## Control Flow

- Pixel-clock validation computes an encoded VCLK post divider and feedback divider from `par->ref_clk_per`, `pll_ref_div`, and requested pixclock. It also folds in ECP divider limits when present.
- Mode conversion via `aty_var_to_pll_ct()` runs VCLK validation and then, on GTB-DSP chips, calculates DSP FIFO thresholds.
- `aty_set_pll_ct()` temporarily disables LCD output when needed, switches to accelerator display mode if required, resets the VCLK generator, updates post-divider and feedback registers, reenables the generator, then programs DSP/DLL registers on GTB-DSP chips before restoring LCD state.
- `aty_init_pll_ct()` reads existing PLL extension state, derives XCLK source/ref-divisor, memory timing delays, FIFO size, DSP loop latency, memory clock feedback multiplier, and optional BIOS-derived defaults. If the user did not request new clock programming, it preserves current memory-clock PLL values. Otherwise it computes PLL reference, XCLK, MCLK, optional SCLK, and disables unused extra-precision VPLL controls.
- Resume programming starts SCLK first when chip and memory clocks differ, waits for lock, then restores reference divider, generator control, memory feedback, extension control, and extra VPLL control.

## Dependencies

- Uses Mach64 CT register definitions and MMIO helpers from the local ATI fbdev environment.
- Depends on `struct atyfb_par` fields such as reference clock period, clock write offset, memory clock periods, RAM type, feature flags, PLL limits, LCD table, and panel width.
- Depends on `struct pll_ct` fields embedded in the union passed from the base driver.
- Conditional paths depend on `CONFIG_FB_ATY_GENERIC_LCD`, `CONFIG_PPC`, and feature checks such as `GTB_DSP`, `XL_DLL`, `FIFO_32`, `MFB_FORCE_4`, `MAGIC_POSTDIV`, and `SDRAM_MAGIC_PLL`.

## Integration Points

- `atyfb_base.c` selects `aty_pll_ct` and `aty_dac_ct` for integrated Mach64 chips during `aty_init()`.
- `atyfb_check_var()` and `atyfb_set_par()` call this file's PLL conversion/programming functions for each mode.
- Suspend/resume paths call `resume_pll` through the operation table before restoring display mode.
- The debug ioctl path in the base file can read/write CT clock fields and calls `aty_set_pll_ct()` directly when debug support is compiled.

## Risks

- PLL calculations use integer arithmetic and encoded hardware limits; off-by-one or overflow behavior can generate invalid clocks.
- DSP threshold calculation is sensitive to RAM type, memory size, FIFO size, LCD scaling, and loop latency. Incorrect values risk display corruption or underruns.
- Programming order matters: comments note that disabling SCLK in the wrong sequence can crash systems, and VCLK programming temporarily manipulates display enable bits.
- LCD shadow-register handling is conditional and must be coordinated with base CRTC/LCD programming.
- Several hardware behaviors are documented with FIXME comments, especially post-divider choices and older DSP detection logic.

## Test and Build Signals

- Build coverage requires `CONFIG_FB_ATY_CT`; additional coverage comes from generic LCD and PowerMac builds.
- Runtime validation should include mode changes across low/high pixel clocks, 8/16/24/32-bpp modes, suspend/resume, and LCD-on/LCD-off configurations.
- GTB-DSP chips need visual checks for FIFO underrun symptoms such as tearing, snow, or unstable output after mode changes.
- Clock-sensitive tests should include user overrides for `pll`, `mclk`, and `xclk`, plus preservation behavior when memory clock programming is disabled.
