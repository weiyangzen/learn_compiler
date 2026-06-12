# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys.h

## Purpose
This header defines the central IPU6 ISYS driver state, platform constants, firmware message buffers, async sensor descriptors, watermark state, and public helpers used by video, queue, CSI-2, and PHY code.

## Important APIs/Data Structures
`struct ipu6_isys` holds media/V4L2 devices, the auxiliary device, power state, CSI IRQ state, stream table and reference counts, firmware communication pointer, reset flags, stream mutexes, platform data, PHY callback, CSI-2 receivers, firmware message lists, notifier, and iWake watermark state. `struct isys_iwake_watermark`, `struct video_stream_watermark`, `struct ltr_did`, `struct ipu6_isys_csi2_config`, and `struct sensor_async_sd` define major subcontracts.

## Control Flow
ISYS probe initializes this state and consumers pass it through queue/video/subdev operations. Firmware message helpers allocate, move, and recycle `struct isys_fw_msgs` instances between the free and firmware-owned lists. Watermark updates aggregate active stream data rates and program power/latency thresholds.

## Dependencies
The header depends on core IPU6 definitions, firmware ISYS ABI, CSI-2 subdevice definitions, video definitions, media device APIs, V4L2 async/device APIs, PM QoS, mutexes, spinlocks, and list primitives.

## Integration Points
It is included by `ipu6-isys.c`, `ipu6-isys-video.c`, and `ipu6-isys-queue.c`. The PCI platform data from `ipu6.h` is stored in `struct ipu6_isys_pdata`, while PHY implementations plug into the `phy_set_power` callback.

## Risks
`struct ipu6_isys` is a broad shared state object, so lock ownership must be respected: `power_lock`, `streams_lock`, `mutex`, `stream_mutex`, `listlock`, and watermark mutex protect different fields. Constants for max streams, queue sizes, dimensions, and SRAM granularity must match firmware and platform data.

## Test/Build Signals
Compilation verifies that all ISYS submodules share consistent types. Runtime signals include correct stream table initialization, valid platform-data pointers, firmware message list health, async notifier binding, and watermark list membership only while streams are active.
