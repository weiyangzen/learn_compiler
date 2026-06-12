# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_g450.c

## Purpose

`matroxfb_g450.c` implements the secondary-output support for Matrox G450/G550-class hardware with the integrated CVE2 TV encoder and DVI output. It computes output timing, programs TV encoder registers through the DAC index/data path, exposes V4L2-style TV controls, and attaches/detaches the alternate outputs to `struct matrox_fb_info`.

## Important APIs/Data Structures

The key data is `g450_controls[]`, which maps V4L2 control descriptors to fields in `minfo->altout.tvo_params`, and `struct output_desc`, which describes PAL/NTSC horizontal and chroma timing targets. `computeRegs()` fills `struct mavenregs` despite targeting the integrated CVE2 encoder. Public entry points are `matroxfb_g450_connect()` and `matroxfb_g450_shutdown()`, both exported for the Matrox base driver.

## Control Flow

Connect takes the `altout.lock`, initializes TV-control defaults, assigns output slot 1 to `matroxfb_g450_altout`, and assigns output slot 2 to a simple DVI altout. During mode setup, `matroxfb_g450_compute()` either computes TV encoder registers and CRTC2 timings for PAL/NTSC or programs a pixel/video PLL for monitor output. `matroxfb_g450_program()` then writes the staged TV register set with `cve2_init_TV()`. Control changes update cached values and immediately poke the corresponding CVE2 registers.

## Dependencies

This file depends on `matroxfb_base.h` state, DAC helpers from `matroxfb_misc.c`, PLL helpers from `g450_pll.h`, Matrox output-mode definitions from `<linux/matroxfb.h>`, V4L2 control IDs, and `do_div()` for 64-bit timing arithmetic.

## Integration Points

It integrates through the Matrox alternate-output callback table: `compute`, `program`, `verifymode`, `getqueryctrl`, `getctrl`, and `setctrl`. The base driver calls the exported connect/shutdown hooks when `devflags.g450dac` indicates this output block is present.

## Risks

TV timing math mutates `struct my_timming` in place, including forcing interlace for TV modes. Register constants are largely undocumented and rely on exact PAL/NTSC tables. `get_ctrl_id()` assumes controls are sorted by ID. CVE2 register accesses are protected by DAC locking, but output slot reassignment relies on callers respecting `altout.lock`.

## Test/Build Signals

Build coverage requires `CONFIG_FB_MATROX_G` and successful linkage with Matrox DAC/PLL helpers. Runtime signals include accepted PAL, NTSC, and monitor modes; stable CRTC2 startup; visible TV/DVI output; and working brightness, contrast, saturation, hue, and test-output controls.
