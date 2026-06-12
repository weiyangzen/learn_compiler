# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/encoder-tfp410.c

## Purpose
This file implements the TI TFP410 DPI-to-DVI encoder as an OMAPDSS output. It bridges an upstream DPI source to a downstream DVI connector and controls an optional power-down GPIO.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in` device, optional `pd_gpio`, data-line count, and current timings. `tfp410_dvi_ops` exposes DVI output callbacks. `tfp410_fix_timings()` forces signal edge and data-enable polarity appropriate for the encoder.

## Control Flow
`tfp410_probe()` requires OF, allocates state, gets optional `powerdown` GPIO initially high, finds upstream source, initializes `dssdev` as DPI input/DVI output, and registers the output. Connect delegates to upstream DPI connect and links source/destination pointers. Enable applies fixed timings, sets data lines if configured, enables upstream DPI, deasserts power-down GPIO, and marks active. Disable asserts power-down and disables upstream DPI.

## Dependencies
The driver depends on GPIO descriptors, platform/OF support, and OMAPDSS DPI/DVI operations.

## Integration Points
The OF compatible is `omapdss,ti,tfp410`. It is an intermediate output for a DVI connector. It registers `ops.dvi`, so downstream DVI connector code treats it as a DVI-capable source.

## Risks
`data_lines` is never parsed in this file, so it remains zero unless future code populates it. Timing setters mutate the caller-provided timings by fixing signal fields. Remove warns if users did not disable/disconnect before teardown but proceeds with cleanup.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_ENCODER_TFP410`. Runtime signals include successful powerdown GPIO acquisition if present, output registration, correct GPIO deassertion on enable, and DVI connector timing checks passing through upstream DPI.
