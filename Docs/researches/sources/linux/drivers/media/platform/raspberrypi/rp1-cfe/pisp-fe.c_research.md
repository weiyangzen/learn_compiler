# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.c

## Purpose
This file implements the PiSP Front End subdevice used by the RP1 CFE driver. It validates FE configuration metadata, writes dirty portions of `struct pisp_fe_config` into hardware registers, programs output/statistics buffer addresses, handles FE interrupts, and exposes FE pad format/link operations.

## Important APIs/data structures
The public APIs are `pisp_fe_isr()`, `pisp_fe_validate_config()`, `pisp_fe_submit_job()`, `pisp_fe_start()`, `pisp_fe_stop()`, `pisp_fe_init()`, and `pisp_fe_uninit()`. `struct pisp_fe_device` from `pisp-fe.h` stores the parent V4L2 device, MMIO base, hardware revision, frame counter, pads, and subdev. `pisp_fe_config_map[]` maps dirty flags to offsets and sizes inside `struct pisp_fe_config` for selective register writes.

## Control flow
Initialization creates `fe_regs` debugfs, reads hardware revision, sets stream/config sink pads and output/stats source pads, initializes a V4L2 subdev, and registers it. Pad setup defaults the stream and output pads to 16-bit Bayer and constrains stream/output codes to formats flagged for FE output or compressed remaps. Link validation accepts links into the stream and config pads only.

At runtime, `pisp_fe_validate_config()` rejects disabled/non-streaming/zero input, invalid output clusters, output sizes that exceed V4L2 node formats, and zero-sized crops/downscales/stats crops that could lock hardware. `pisp_fe_submit_job()` fills DMA addresses for enabled outputs/stats, programs ilines interrupts, writes mandatory and dirty config sections, and queues the job. `pisp_fe_isr()` latches status registers, clears interrupt status, traces the IRQ, and reports SOF/EOF for output/stat pads. Start and stop reset/enable interrupts or abort and clear hardware.

## Dependencies
The file depends on PiSP FE UAPI config/statistics structures, V4L2 subdev/media APIs, vb2 DMA-contig for output address extraction, runtime PM for debugfs register reads, tracepoints from `cfe-trace.h`, and format helpers from `cfe.h`.

## Integration points
`cfe.c` owns the FE node queues and calls this file to validate FE config buffers, submit synchronized FE jobs, start/stop FE hardware when the media graph routes CSI2 to FE, and process FE interrupts. User space supplies `V4L2_META_FMT_RPI_FE_CFG` config buffers and receives FE image/stat outputs through linked video/meta nodes.

## Risks
Hardware lockup avoidance depends on strict config validation for input, output clusters, crop sizes, and stats crop. Dirty-flag handling mutates the config buffer copy and controls which register ranges are updated; stale dirty flags or missing map entries can leave hardware with mixed old/new state. `pisp_fe_submit_job()` assumes enabled output buffers exist after validation by the CFE scheduler.

## Test/build signals
Build signals include availability of PiSP FE UAPI headers and media subdev support. Runtime signals include `pisp-fe` subdev registration, FE hardware version log, `fe_regs` debugfs reads, accepted/rejected config buffers according to validation, SOF/EOF trace events, image/stat buffer completion through `cfe.c`, and no nonzero FE status after stop.
