# Research: sources/linux/drivers/media/platform/st/stm32/stm32-csi.c

## Purpose
This file implements the STM32 CSI-2 receiver as a V4L2 subdevice and media bridge. It configures D-PHY lanes, maps media-bus codes to CSI-2 data types and internal input formats, controls virtual channel 0 streaming, forwards streams to an upstream sensor/bridge, and counts protocol/PHY errors.

## Important APIs and Data Structures
- Register macros define CSI control, PHY, lane merger, virtual-channel filter, interrupt, status, and error registers.
- `struct stm32_csi_dev` stores resources, clocks/regulators, lane mapping, error counters, V4L2 subdevice/notifier state, pads, and the bound upstream subdevice.
- `struct stm32_csi_fmts` maps media-bus code to MIPI CSI-2 datatype, internal input format, and bits per pixel.
- `snps_stm32mp25[]` maps target Mbps to D-PHY `hsfreqrange` and oscillator target values.
- Pad ops implement media-bus code enumeration, format set/get, stream enable/disable, and default state initialization.
- IRQ thread records SR0/SR1 error counters and clears error flags.

## Control Flow
Probe allocates device state, maps registers, gets bulk clocks and regulators, requests a threaded IRQ, parses the device-tree endpoint for CSI-2 lane count/order, registers an async notifier for the upstream source, initializes a two-pad V4L2 subdevice, resets the hardware, enables runtime PM, and registers the subdevice. Format setting validates the requested media-bus code and mirrors sink format to source format.

Stream enable starts by computing link frequency from the remote source pad with the selected bits-per-pixel and lane count. It chooses a D-PHY table entry, resumes runtime PM, programs lane merger and interrupts, initializes the D-PHY test interface, enables lanes and PHY, starts virtual channel 0 with datatype filtering or AllDT for JPEG, then enables the upstream source stream. Stream disable stops the upstream source, stops VC0, disables D-PHY/interrupts/CSI, and drops runtime PM.

## Dependencies
The driver depends on clocks, regulators, resets, runtime PM, MMIO polling, MIPI CSI-2 datatype definitions, V4L2 fwnode parsing, V4L2 subdevice state/streams APIs, async notifier support, and media entity pads/links. It supports compatible `st,stm32mp25-csi`.

## Integration Points
The subdevice links an upstream fwnode remote source to its sink pad and exposes a source pad to downstream capture or processing entities. It can integrate with DCMIPP on MP25 through a CSI-2 D-PHY media link. It forwards stream on/off to the bound source subdevice using `v4l2_subdev_enable_streams()`/`disable_streams()`.

## Risks
Only up to two data lanes are supported, and invalid lane IDs reject streaming. Link-frequency calculation depends on the upstream subdevice exposing correct link-frequency data; missing or out-of-range values prevent stream start. The PHY table caps at 2500 Mbps, so faster configurations fail with `-ERANGE`. JPEG enables AllDT filtering, which is permissive by design. Error counters are informational and do not automatically stop streaming.

## Test and Build Signals
`CONFIG_VIDEO_STM32_CSI` builds this file as `stm32-csi.o`. Runtime signals include successful probe with reported lane count, media link creation to the upstream source, subdev node registration, successful format enumeration for YUV/RGB/Bayer/JPEG codes, stream enable at valid link frequencies, and `log_status` showing zero or explainable SR0/SR1 error counts.
