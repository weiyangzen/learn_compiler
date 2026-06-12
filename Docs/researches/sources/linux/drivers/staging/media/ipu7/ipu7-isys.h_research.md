# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys.h

## Purpose
This header defines the top-level IPU7 ISYS state object and shared constants for firmware queues, image bounds, stream limits, and firmware-call timeout. It provides the common declarations used by the ISYS platform, CSI2, video, and queue layers.

## Important APIs/Data Structures
- ISYS constants define entity naming, max firmware streams, firmware queue sizes, min/max frame dimensions, and timeout conversion.
- `struct isys_fw_log` tracks firmware log storage under a mutex.
- `struct ipu7_isys` owns media/V4L2 devices, bus device, power and stream locks, stream array/refcounts, firmware/syscom state, CSI2 receiver array, request and message-buffer lists, async notifier, QoS request, and subsystem config DMA state.
- `struct isys_fw_msgs` is a DMA-backed union for firmware frame or stream messages plus list node and DMA address.
- `struct ipu7_isys_csi2_config` and `struct sensor_async_sd` carry async sensor endpoint configuration.
- Public prototypes expose firmware message-buffer lifecycle, ISR entry, and hardware setup.

## Control Flow
The header has no direct logic. The object is allocated during probe, populated by media/firmware/MMU setup, referenced throughout streaming and ISR paths, and torn down on remove.

## Dependencies
It includes Linux list/mutex/spinlock/PM QoS types, media device/V4L2 async headers, firmware ABI headers, and local IPU7/CSI2/video headers.

## Integration Points
Every file in this work item either includes this header directly or depends on the state it defines. Queue and video code use stream arrays, locks, and message-buffer pools. CSI2 code uses the owning `isys` pointer for base MMIO, device logging, and platform data. ISR and runtime PM code operate on power, CSI masks, and firmware syscom fields.

## Risks
Because `struct ipu7_isys` is a shared mutable object, lock ownership must remain clear: `power_lock`, `streams_lock`, `mutex`, `stream_mutex`, and `listlock` protect different subsets. Firmware stream max and array sizes must match ABI expectations. The message-buffer union assumes all command payloads fit in the largest union member.

## Test/Build Signals
Compiler coverage should catch ABI field and type mismatches. Runtime signals include stable stream refcounts, no list corruption in firmware message pools, correct media graph state, and clean runtime PM power transitions.
