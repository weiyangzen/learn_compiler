# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/Makefile

## Purpose
This Makefile builds the sun6i CSI composite object from core, bridge, and capture implementation files.

## Important APIs/Data Structures
Kbuild variable `sun6i-csi-y` aggregates `sun6i_csi.o`, `sun6i_csi_bridge.o`, and `sun6i_csi_capture.o`. `obj-$(CONFIG_VIDEO_SUN6I_CSI)` selects the final object.

## Control Flow
If `VIDEO_SUN6I_CSI` is enabled, Kbuild compiles all three source files and links them into `sun6i-csi.o`.

## Dependencies
It depends on the shared headers `sun6i_csi.h`, `sun6i_csi_bridge.h`, `sun6i_csi_capture.h`, and `sun6i_csi_reg.h` keeping declarations aligned with implementation files.

## Integration Points
The object split follows runtime ownership: platform resources and IRQ in `sun6i_csi.c`, input/media bridge in `sun6i_csi_bridge.c`, and video-node/vb2 capture in `sun6i_csi_capture.c`.

## Risks
Dropping any component creates unresolved symbols such as bridge/capture setup or interrupt callbacks. The compact one-line aggregate makes accidental object removal easy to miss in review.

## Test/Build Signals
The main signal is successful link of `sun6i-csi.o`. Undefined-reference failures indicate a Makefile/header mismatch.
