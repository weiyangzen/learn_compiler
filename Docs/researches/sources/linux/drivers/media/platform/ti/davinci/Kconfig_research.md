# Research: sources/linux/drivers/media/platform/ti/davinci/Kconfig

## Purpose
This Kconfig fragment exposes build options for the TI DaVinci VPIF display and capture V4L2 drivers.

## Important APIs/Data Structures
The two symbols are `VIDEO_DAVINCI_VPIF_DISPLAY` and `VIDEO_DAVINCI_VPIF_CAPTURE`. Both are tristate options constrained by `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `ARCH_DAVINCI || COMPILE_TEST`, and `I2C`. Display selects `VIDEOBUF2_DMA_CONTIG` and optional encoder/filter subdrivers `VIDEO_ADV7343` and `VIDEO_THS7303` under `MEDIA_SUBDRV_AUTOSELECT`. Capture selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_FWNODE`.

## Control Flow
There is no runtime control flow. Configuration controls whether the Makefile builds `vpif.o` with either `vpif_display.o` or `vpif_capture.o`.

## Dependencies
The symbols depend on the V4L2 platform-driver stack, video device core, I2C, DaVinci architecture support or compile-test builds, and contiguous videobuf2 DMA memory. Capture also depends on firmware-node media parsing through selected `V4L2_FWNODE`.

## Integration Points
The selected symbols are consumed by `sources/linux/drivers/media/platform/ti/davinci/Makefile`. Help text tells users that module builds produce `vpif.ko` plus either `vpif_display.ko` or `vpif_capture.ko`.

## Risks
Enabling both display and capture causes both Makefile lines to include `vpif.o`, so build-system handling must avoid duplicate shared-object surprises. Optional subdevice autoselection is display-only in this fragment; capture subdevices must be provided by platform data, device tree, or other config selections.

## Test/Build Signals
Visible config prompts should appear under V4L platform drivers when dependencies are met. `allyesconfig`/`COMPILE_TEST` builds should compile the VPIF sources, and module builds should emit the shared VPIF module plus the selected capture/display module.
