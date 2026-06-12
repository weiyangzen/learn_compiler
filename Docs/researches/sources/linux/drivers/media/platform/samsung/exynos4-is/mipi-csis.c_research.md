# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/mipi-csis.c

## Purpose
This file implements the Samsung S5P/Exynos MIPI-CSI2 receiver subdevice. It parses device-tree CSI endpoint data, controls CSIS clocks/regulators/PHY, configures data lanes and pixel formats, handles CSIS interrupts, and exposes V4L2 subdev pad operations.

## Important APIs/Data Structures
The main state is `struct csis_state`, holding locks, pads, subdev, PHY, MMIO, regulators, clocks, interrupt mask, lane and format settings, packet buffer, and event counters. Format descriptions are in `struct csis_pix_format` and `s5pcsis_formats[]`. Subdev operations are `s5pcsis_subdev_ops`; platform binding uses `s5pcsis_probe()` and `s5pcsis_remove()`.

## Control Flow
Probe allocates state, matches SoC data, parses endpoint properties, validates lanes, gets PHY/MMIO/IRQ/regulators/clocks, sets the CSIS clock rate, requests IRQ, initializes the subdev and pads, and enables runtime PM. Stream-on clears counters, resumes runtime PM, resets hardware, programs lanes/format/settle/alignment, enables the system and interrupts, and marks streaming. Stream-off disables interrupts and the receiver, logs counters when debug is enabled, and releases runtime PM. IRQ handling copies non-image packet data if requested, increments event counters, logs debug events, and clears interrupt status.

## Dependencies
It depends on Linux clock, regulator, PHY, platform, IRQ, runtime PM, OF graph, V4L2 fwnode/subdev APIs, and local constants from `mipi-csis.h`.

## Integration Points
`media-dev.c` registers this subdev as a CSIS entity and creates immutable links from MIPI sensors into its sink pad and links from its source pad to FIMC/FIMC-LITE entities. The source and sink formats are shared by pad operations, so downstream format validation relies on this subdev's negotiated media-bus code and size.

## Risks
Stream-on returns `-EBUSY` if suspended, so system sleep state interactions must be tested. Runtime PM resume restarts streaming if `ST_STREAMING` was set. Packet-buffer copying uses a caller-provided buffer once, under spinlock protection. Lane count and endpoint port parsing are strict and can fail probe on malformed device trees.

## Test/Build Signals
Build should cover supported compatibles for s5pv210, exynos4210, and exynos5250. Runtime validation includes endpoint parsing, lane count limits, regulator/PHY/clock sequencing, format enumeration and set/get on both pads, interrupt counters, non-image packet receive, and suspend/resume while streaming.
