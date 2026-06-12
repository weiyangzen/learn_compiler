# Research: sources/linux/drivers/media/platform/amlogic/c3/Makefile

## Purpose
This Makefile descends into the Amlogic C3 media component directories. It routes the C3 ISP, MIPI adapter, and MIPI CSI-2 drivers into Kbuild.

## Important APIs/Data Structures
The file consists of unconditional `obj-y` entries for `isp/`, `mipi-adapter/`, and `mipi-csi2/`.

## Control Flow
Kbuild enters each child directory when the Amlogic C3 directory is visited. Each child Makefile then decides whether to emit objects based on its own Kconfig symbol.

## Dependencies
The file depends on Kbuild recursion and on child Makefiles. The ISP child depends on `CONFIG_VIDEO_C3_ISP`.

## Integration Points
The `isp/` entry reaches `drivers/media/platform/amlogic/c3/isp/Makefile`, which links `c3-isp-capture.o` and other ISP components into `c3-isp.o`. This Makefile is reached from `amlogic/Makefile`.

## Risks
Because all child directories are unconditional, syntax or dependency mistakes in any child Makefile can affect builds even when a driver is disabled. The directory list should remain synchronized with `amlogic/c3/Kconfig`.

## Test/Build Signals
Enabling `CONFIG_VIDEO_C3_ISP` should cause traversal into `isp/` and link the ISP object set. Disabled ISP builds should still parse the child Makefile without emitting `c3-isp.o`.
