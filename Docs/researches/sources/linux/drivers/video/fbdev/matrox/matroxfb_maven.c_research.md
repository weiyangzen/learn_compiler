# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_maven.c

## Purpose

`matroxfb_maven.c` drives the external Matrox MGA-TVO "Maven" encoder found on some G200/G400 boards. It is an I2C client driver that attaches a secondary output to the primary Matrox framebuffer, computes PAL/NTSC/monitor timings, programs Maven registers over I2C, and exposes TV tuning controls.

## Important APIs/Data Structures

`struct maven_data` binds an I2C client to the owning `struct matrox_fb_info` and records chip version B/C. `maven_controls[]` maps brightness, contrast, saturation, hue, gamma, test output, and deflicker controls into `altout.tvo_params`. `struct mavenregs` is filled with TV or monitor register values. `maven_altout` is the callback table consumed by the Matrox output framework.

## Control Flow

The `module_i2c_driver()` registration binds clients named `maven`. Probe verifies SMBus/I2C capabilities, allocates `maven_data`, and `maven_init_client()` attaches `maven_altout` to output slot 1 under `altout.lock`. Mode computation calls `maven_compute_timming()`, which selects PAL/NTSC tables, searches for exact Maven clocks, and fills scaling/timing registers, or computes monitor PLL/timing registers. Programming writes monitor registers directly or calls the longer `maven_init_TV()` sequence for TV output. Remove detaches the altout and frees client data.

## Dependencies

The file depends on Linux I2C core, SMBus helpers, `matroxfb_base.h`, `matroxfb_misc.h`, DAC1064 PLL code, V4L2 control IDs, `<linux/matroxfb.h>` output modes, and 64-bit division helpers.

## Integration Points

The Matrox bit-banged I2C adapter supplies the client and embeds `struct i2c_bit_adapter`, whose adapter points back to `minfo`. The base output framework calls Maven `compute`, `program`, `start`, mode verification, and control callbacks.

## Risks

Many register values and timing formulas are empirical and marked with comments such as unknown or FIXME. `maven_get_reg()` returns `dst` even after a failed transfer, which can propagate stale stack data. Control ordering assumptions mirror the G450 code. TV clock search can fail for unsupported timings, returning `-EINVAL`.

## Test/Build Signals

Build signals include I2C client driver compilation and references to Matrox helper symbols. Runtime signals include successful I2C capability checks, Maven version detection via register `0xB2`, registration of the secondary output, working PAL/NTSC/monitor modes, and live response to TV controls.
