# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_compat_css20.c

## Purpose
This file is the AtomISP compatibility layer over Intel's CSS 2.x camera firmware API. It translates driver state in `struct atomisp_sub_device` into CSS stream, pipe, frame, buffer, statistics, metadata, interrupt, and ISP-parameter operations. It also provides the CSS hardware-access callbacks that read and write ISP MMIO through AtomISP's mapped PCI BAR.

## Important APIs/Data Structures
Important exported APIs include `atomisp_css_load_firmware`, `atomisp_css_init`, `atomisp_css_uninit`, `atomisp_create_pipes_stream`, `atomisp_destroy_pipes_stream`, `atomisp_css_start`, `atomisp_css_stop`, `atomisp_css_queue_buffer`, `atomisp_css_dequeue_buffer`, statistic-buffer allocation/free helpers, pipe-output configuration helpers, format/input configuration helpers, ISP parameter setters/getters, DIS/DVS helpers, table allocation/free wrappers, debug dump hooks, and `atomisp_css_isr_thread`.

The main data structures are `struct atomisp_stream_env` from the header, CSS objects such as `struct ia_css_stream`, `struct ia_css_pipe`, `struct ia_css_pipe_config`, `struct ia_css_stream_config`, `struct ia_css_frame_info`, `struct ia_css_buffer`, and AtomISP-owned queues for `struct atomisp_s3a_buf`, `struct atomisp_dis_buf`, and `struct atomisp_metadata_buf`. Local helpers use `enum frame_info_type` to select which CSS frame info to return and `struct bayer_ds_factor` to encode downscale ratios.

The file owns a global `mmio_lock` because ISP2400 silicon can hard-hang on concurrent MMIO. All `atomisp_css2_hw_store_*`, `atomisp_css2_hw_load_*`, and byte-copy MMIO callbacks mask the CSS address and serialize access.

## Control Flow
Firmware setup starts with `atomisp_css_load_firmware`, which installs MMIO callbacks and debug printers into `isp->css_env`, then calls `ia_css_load_firmware`. Runtime CSS init calls `hmm_get_mmu_base_addr`, `ia_css_init`, and enables the CSS input-system event queue.

Pipeline setup is split into pipe creation and stream creation. `atomisp_create_pipes_stream` creates per-mode CSS pipes with `ia_css_pipe_create` or `ia_css_pipe_create_extra`, applies mode-specific extras such as digital zoom, reduced video pipe, raw binning, YUV downscale, or DVS delay, and then creates CSS streams with all enabled pipes. Rollback destroys already-created pipes and streams on error. `atomisp_css_update_stream` fully destroys and recreates the CSS graph.

Starting calls `ia_css_start_sp` and then `ia_css_stream_start` for each existing stream. On failure it destroys the CSS graph, stops SP, and recreates the graph because `ia_css_stop_sp` has API-ordering restrictions. Stopping reverses the flow: destroy streams/pipes, reset raw-buffer bookkeeping, stop SP, optionally reset CSS configs, splice statistics/metadata queues back to free lists, flush parameter queues, and free CSS parameters.

Configuration helpers mutate pending `stream_config` and `pipe_configs` before the graph is created or updated. Output and viewfinder configuration marks `update_pipe`; post-processing configuration computes capture, preview, and video downscale/BDS/DVS settings; input helpers set resolution, bayer order, input format, MIPI port, ISYS stream validity, two-pixels-per-clock, and continuous raw-buffer counts.

Buffer flow wraps `ia_css_pipe_enqueue_buffer` and `ia_css_pipe_dequeue_buffer`. Separate wrappers queue output frames, metadata, 3A statistics, and DVS/DIS statistics. Statistics allocation maps CSS/HMM allocations into CPU-visible maps and free paths undo both the maps and underlying CSS allocations.

Interrupt handling in `atomisp_css_isr_thread` drains CSS PSYS events, maps CSS pipe pointers back to AtomISP stream IDs, translates temporary pipe IDs, handles firmware assert/warning events, and dispatches completed frame/statistic/metadata events to `atomisp_buf_done`.

## Dependencies
This file depends on AtomISP core state from `atomisp_internal.h`, CSS ABI headers such as `ia_css.h`, `ia_css_debug.h`, `ia_css_isys.h`, and `sh_css_hrt.h`, HMM/MMU helpers, V4L2 event types, Linux runtime PM and MMIO primitives, and command-layer helpers from `atomisp_cmd.h`. It also calls into buffer completion and parameter helpers defined outside this listed file set.

## Integration Points
`atomisp_fops.c` and `atomisp_ioctl.c` call the queue, stream start/stop, statistic allocation, and frame-info APIs. `atomisp_subdev.c` calls input/output configuration helpers when pad formats and selections change. `atomisp_csi2.c` calls `atomisp_css2_hw_store_32` for CSI-2 timing registers. The driver's IRQ thread or work path enters `atomisp_css_isr_thread` after low-level interrupt translation.

## Risks
The largest risk is CSS graph lifetime ordering: many helpers assume `isp->mutex` serialization and valid `stream_env` pipe pointers. Recreating streams in `__get_frame_info` is expensive and can expose ordering bugs. MMIO access is globally serialized, but incorrect address masking or missing serialization in new code could hang hardware. Statistics and metadata ownership is list-based and can leak or double-free if buffers are moved without matching queue counters. Several code paths copy user pointers for DVS coefficients/statistics and must preserve size/grid validation. The file contains hardware/FW workarounds and FIXME comments, especially for ISP2401, copy mode, DVS, and stream parameter application.

## Test/Build Signals
Build signals include successful compilation against CSS, HMM, V4L2, and AtomISP command headers. Runtime signals are firmware load/init success, successful stream creation/start, absence of CSS FW_ASSERT events, valid frame-info queries before buffer allocation, queue/dequeue success, and clean stop/restart cycles. Useful test coverage would stream preview/video/capture modes, raw/copy mode, DVS enabled and disabled, metadata and 3A statistic delivery, firmware assert recovery, and repeated stream-on/stream-off cycles.
