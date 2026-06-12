# Research: sources/linux/drivers/media/platform/microchip/microchip-isc-base.c

## Purpose
This file provides the shared Microchip ISC/XISC V4L2 capture implementation. It handles vb2 queues, media-controller validation, format negotiation, DMA start/stop, interrupt completion, AWB histogram processing, V4L2 controls, async subdevice binding, and media-device setup.

## Important APIs/data structures
The code operates on `struct isc_device`, `struct isc_buffer`, `struct isc_format`, `struct fmt_config`, and `struct isc_ctrls` from the shared header. Exported entry points include `microchip_isc_interrupt`, `microchip_isc_pipeline_init`, `microchip_isc_subdev_cleanup`, `isc_find_format_by_code`, `isc_mc_init`, `isc_mc_cleanup`, `microchip_isc_async_ops`, and `microchip_isc_regmap_config`.

## Control flow
Async completion initializes work, queues, controls, the video node, scaler links, and media device registration. Format setting chooses a controller format, computes RLP/DMA layout, and stores try/current configuration. Link validation reads the active sensor format, validates conversion legality, configures the pipeline bitmap, and activates configuration. Streaming starts the upstream subdevice, resumes PM, programs PFE/RLP/DMA/pipeline/histogram state, enables DMA interrupts, and starts the first queued buffer. The IRQ marks completed buffers, starts the next buffer, and schedules AWB work on histogram completion.

## Dependencies
The file depends on regmap, runtime PM, V4L2 controls/ioctls/subdevs, media controller, fwnode graph binding, and `videobuf2-dma-contig`. Product-specific callbacks and offsets are supplied by the SAMA5D2 and SAMA7G5 front ends.

## Integration points
The common base is linked into both ISC and XISC modules. It calls product hooks for DPC, CSC, CBC, color correction, gamma, RLP, controls, and pipeline adaptation. It links the bound camera subdevice through the scaler entity into the video device.

## Risks
DMA and AWB share hardware state and require careful locking between IRQ, workqueue, and stop paths. Non-RAW direct-dump paths bypass much of the conversion pipeline. Format mismatch between subdevice active size and capture size returns `-EPIPE`, so graph validation is critical. Error paths must preserve vb2 buffer state and avoid leaving runtime PM references active.

## Test/build signals
Build signal is successful `microchip-isc-common.o` compilation and symbol export resolution. Runtime signals include media graph registration, `VIDIOC_ENUM_FMT`, link validation, streaming with buffer completion timestamps/sequences, histogram interrupts, and AWB control updates without queue errors.
