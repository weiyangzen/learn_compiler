# Research: sources/linux/include/media/vsp1.h

## Purpose
This header defines the public in-kernel API for Renesas VSP1/VSPX media blocks. It exposes two integration surfaces: a display-unit interface for DRM/DU composition pipelines and an ISP interface for VSPX-assisted RAW/config DMA jobs.

## Important APIs and Data Structures
Display integration uses `vsp1_du_init()`, `vsp1_du_setup_lif()`, `vsp1_du_atomic_begin()`, `vsp1_du_atomic_update()`, `vsp1_du_atomic_flush()`, and scatterlist map/unmap helpers. Display data structures include `vsp1_du_lif_config`, `vsp1_du_atomic_config`, CRC/writeback config structures, and status bits such as `VSP1_DU_STATUS_COMPLETE`. ISP integration uses `vsp1_isp_init()`, buffer allocation/free helpers, streaming start/stop, job prepare/run/release, and `vsp1_isp_job_desc`, `vsp1_isp_buffer_desc`, and `vsp1_vspx_frame_end`.

## Control Flow
For display, a consumer initializes the VSP device, configures the LIF output, begins an atomic update, supplies per-plane configuration for RPF inputs, then flushes the pipeline with optional CRC/writeback configuration and completion callback. For ISP, a consumer initializes the device, allocates needed buffers, starts streaming with a frame-end callback, prepares jobs to create display lists, runs prepared jobs, and releases unused jobs during stream stop.

## Dependencies
The header depends on scatterlist, kernel types, V4L2 pixel formats, DMA address types, and `struct device`. It is hardware-specific to Renesas VSP1/VSPX and expects implementation support from the VSP driver.

## Integration Points
It connects Renesas display drivers, ISP drivers, DMA buffer management, V4L2 format descriptions, and VSP display-list execution. The DU callbacks report composition completion, writeback, and CRC status back to the display pipeline.

## Risks
The ISP ConfigDMA path has strict minimum pair-count behavior documented in the header; too few register pairs can corrupt output or freeze operation. Callbacks are promised exactly once per atomic flush when configured, so implementation bugs can deadlock display consumers. DMA addresses and scatterlist mappings must remain valid until the VSP operation completes.

## Test and Build Signals
Build coverage requires Renesas VSP support and consumers using this in-kernel API. Runtime signals include successful LIF setup, atomic plane updates at multiple formats/sizes, callback status and CRC correctness, writeback completion, balanced map/unmap and alloc/free calls, and ISP job prepare/run/release behavior during stream stop.
