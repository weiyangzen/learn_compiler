# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css.c

## Purpose

`sh_css.c` is the central host-side coordinator for the Intel AtomISP Camera Imaging CSS subsystem. It exposes much of the `ia_css_*` public control surface for firmware loading, CSS initialization, stream and pipe creation, binary selection, host pipeline construction, SP startup/shutdown, buffer queueing, event dequeueing, and stream stop/unload behavior.

The file bridges driver-facing stream/pipe configuration to lower-level ISP/SP/input-system primitives. It converts `ia_css_stream_config` and `ia_css_pipe_config` into input-system descriptors, selected ISP binaries, SP thread mappings, host pipeline stage graphs, buffer queue mappings, and software events consumed by the SP firmware.

## Important APIs and Data Structures

- Global CSS state:
  - `struct sh_css my_css` stores global runtime defaults, active pipe slots, MIPI frame sizing, IRQ configuration, continuous capture controls, and pipe numbering state.
  - `sh_css_printf` is initialized from the driver environment and used by CSS debug infrastructure.
  - `struct sh_css_save my_css_save` stores suspend/resume-oriented state: mode, MMU base, IRQ type, copied environment, loaded firmware pointer, and up to `MAX_ACTIVE_STREAMS` stream seeds.
  - `struct sh_css_stream_seed` records a stream config, pipe configs, pipe handles, and original handle locations so streams can be reconstructed across power transitions.
  - `hmm_buffer_record[MAX_HMM_BUFFER_NUM]` tracks HMM-backed queue buffer descriptors while they are owned by the SP queues, validating dequeued buffers against expected type and kernel pointer.

- Initialization and firmware APIs:
  - `ia_css_load_firmware()` loads firmware blobs with `sh_css_load_firmware()` and initializes binary metadata with `ia_css_binary_init_infos()`.
  - `ia_css_unload_firmware()` tears down binary and firmware state if binaries were loaded.
  - `ia_css_init()` initializes queues, pipelines, device access, MMU page table base, resource manager, MIPI subsystem, interrupts, GPIO flash strobe output, refcounts, CSS params, SP firmware control state, DMA burst sizes, input system state, and default GDC LUT storage.
  - `ia_css_uninit()` releases CSS params, refcounts, resource manager state, SP firmware, MIPI frames, SP globals, and input-system state.
  - `ia_css_start_sp()` starts SP/ISP execution, waits for SP initialization, initializes host/SP control variables, sets up buffer queues, and dumps queue information.
  - `ia_css_stop_sp()` sends the host-to-SP terminate command, waits for SP and ISP idle/terminated state, releases tracked HMM queue records, and clears pending parameter sets.

- Pipe APIs:
  - `ia_css_pipe_config_defaults()` and `ia_css_pipe_extra_config_defaults()` populate driver-visible default configs.
  - `ia_css_pipe_create()` and `ia_css_pipe_create_extra()` allocate a pipe, assign a unique `pipe_num`, apply output/viewfinder/downscale/bayer settings, and initialize per-pipe info placeholders.
  - `ia_css_pipe_destroy()` frees continuous frames, metadata buffers, internal copy pipes, video delay/TNR frames, scaler LUTs, shading tables, pipeline state, and the pipe number reservation.
  - `ia_css_pipe_get_info()`, `ia_css_pipe_has_dvs_stats()`, `ia_css_pipe_override_frame_format()`, `ia_css_pipe_get_pipeline()`, `ia_css_pipe_get_pipe_num()`, and `ia_css_pipe_get_isp_pipe_version()` provide pipe metadata and accessors.

- Stream APIs:
  - `ia_css_stream_config_defaults()` sets stream defaults such as online mode, left padding, pixels per clock, and CSI RX count.
  - `ia_css_stream_create()` validates stream/pipe configuration, allocates stream state, attaches pipes, configures input mode details, initializes ISP parameters, creates internal copy/capture pipe links for continuous capture, loads binaries, computes pipe info, maps SP threads and queues, creates empty host pipeline structures, and records stream save seeds.
  - `ia_css_stream_start()` builds host-side pipeline stages, registers CSI RX streams when needed, initializes MIPI size checks, configures the input network, then starts the relevant pipe threads through the SP event queue.
  - `ia_css_stream_stop()` requests pipeline stop and clears MIPI size-check slots for older input system paths.
  - `ia_css_stream_has_stopped()`, `ia_css_stream_destroy()`, `ia_css_stream_unload()`, `ia_css_stream_get_info()`, `ia_css_stream_get_format()`, `ia_css_stream_get_two_pixels_per_clock()`, and binary lookup accessors expose stream status and related binary handles.

- Buffer and event APIs:
  - `ia_css_pipe_enqueue_buffer()` wraps frames, stats, metadata, cookies, and timing data into `struct sh_css_hmm_buffer`, stores it in an HMM vbuf, enqueues the vbuf address to the mapped SP queue, tracks it in `hmm_buffer_record`, and posts `IA_CSS_PSYS_SW_EVENT_BUFFER_ENQUEUED`.
  - `ia_css_pipe_dequeue_buffer()` dequeues HMM buffer descriptors, validates the record and kernel pointer, reconstructs the public `ia_css_buffer`, updates frame/stat metadata, releases the vbuf, and posts `IA_CSS_PSYS_SW_EVENT_BUFFER_DEQUEUED`.
  - `ia_css_dequeue_psys_event()` decodes SP PSYS events into `struct ia_css_event`, including timer two-part events, firmware warnings/asserts, frame-tagged capture redirection, and ACC stage completion firmware handles.
  - `ia_css_dequeue_isys_event()` decodes input-system EOF events.

## Control Flow

The normal setup flow is firmware load, CSS init, SP start, pipe creation, stream creation, stream start, queueing/dequeueing buffers and events, stream stop/destroy, SP stop, and CSS uninit.

During `ia_css_init()`, the file resets global CSS defaults, initializes global helper subsystems, records MMU and IRQ settings in `my_css_save`, enables IRQ channels, configures flash GPIO, initializes refcounts and parameter handling, loads SP firmware through `ia_css_spctrl_load_fw()`, validates that HRT is idle, selects ISP2400 versus ISP2401 DMA burst size, initializes ISYS, and stores default GDC LUTs. `ia_css_start_sp()` later starts SP/ISP firmware and initializes queue/control state only after the SP is running.

Pipe creation is split between generic allocation and mode-specific configuration. `create_pipe()` initializes defaults through `init_pipe_defaults()`, reserves a global pipe number in `my_css.all_pipes`, and returns an allocated pipe. `ia_css_pipe_create_extra()` then copies caller config, applies extra config defaults, initializes DVS delay, derives YUV/bayer downscale frame info, configures output and viewfinder frame info, and leaves binary loading for stream creation.

`ia_css_stream_create()` is the main configuration expansion point. It validates MIPI and metadata requirements, allocates a stream and pipe array, adjusts ISP2401 online/buffered-sensor semantics, initializes raw buffer counts and raw-pool locking, configures RX or PRBS mode for older input systems, attaches the stream to each pipe, initializes ISP parameter storage, updates sensor binning and shading-table state, creates hidden copy pipes and capture links for continuous capture, loads mode-specific binaries, fills output/shading/grid/viewfinder info, marks pipes active, maps SP threads, maps buffer queues, and creates the host pipeline skeleton.

Binary loading is mode-specific:

- Preview, video, capture, copy, and YUVPP each select different binary sets.
- `load_video_binaries()` selects video, optional copy, optional VF post-processing, optional cascaded YUV scaler, delay frames, and TNR reference frames.
- `load_capture_binaries()` dispatches between raw copy, bayer, primary, advanced, and low-light capture paths. Primary capture may select multiple primary stages, capture post-processing, LDC, VF post-processing, YUV scaler stages, and ISP copy binaries based on mode, output resolution, XNR, digital zoom, DVS, input mode, and ISP version.
- `copy_on_sp()` recognizes the special binary/JPEG raw-copy path handled directly by the SP.

Pipeline construction happens at stream start. `ia_css_stream_start()` calls `create_host_pipeline()`, then configures CSI RX/input network, then calls `sh_css_pipe_start()`. The host pipeline builders clean each pipeline, initialize input/output/VF frame descriptors, add copy/ISP/YUV scaler/VF/capture stages through `ia_css_pipeline_create_and_add_stage()`, and finalize stage linkage. `sh_css_pipe_start()` dispatches to `preview_start()`, `video_start()`, `capture_start()`, or `yuvpp_start()`, updates ISP params unless the SP copy path is used, sends `IA_CSS_PSYS_SW_EVENT_START_STREAM` for the active SP thread, and also starts extra copy/capture threads for continuous capture.

Input-network control differs by hardware generation. ISP2400 paths configure CSI RX directly and MIPI size checks in SP group config. ISP2401 paths translate stream config into virtual input-system descriptors, calculate virtual stream configs in `sh_css_sp_group.pipe_io[sp_thread_id].input`, and register/unregister valid virtual streams with CSI RX.

Stop and destruction are intentionally separated. `ia_css_stream_stop()` only requests pipeline stop. `ia_css_stream_destroy()` uninitializes ISP parameters, destroys ISP2401 virtual streams, frees leftover buffered-sensor MIPI frames, unregisters CSI RX, unmaps queues and SP threads, clears pipe-to-stream references including hidden copy pipes, unloads binaries, removes save seeds, and frees stream storage. `ia_css_pipe_destroy()` must be called after stream destruction because it rejects pipes still attached to a stream.

## Dependencies

This file depends on Linux kernel allocation and memory helpers through `linux/mm.h`, `linux/slab.h`, and `linux/vmalloc.h`, and on many local AtomISP/CSS modules:

- Firmware and binary selection: `sh_css_firmware.h`, `ia_css_binary.h`, `ia_css_pipe_binarydesc.h`, `ia_css_pipe_stagedesc.h`, `ia_css_spctrl.h`, `ia_css_version_data.h`.
- Public and internal CSS objects: `ia_css.h`, `sh_css_internal.h`, `sh_css_struct.h`, `ia_css_stream.h`, `ia_css_pipe.h`, `ia_css_frame.h`, `ia_css_buffer.h`.
- Pipeline and parameter management: `ia_css_pipeline.h`, `sh_css_params.h`, `sh_css_params_internal.h`, `sh_css_param_shading.h`, `ia_css_refcount.h`, `ia_css_rmgr.h`.
- Input system and MIPI: `ia_css_isys.h`, `sh_css_mipi.h`, `ia_css_ifmtr.h`, `input_system.h`, `ia_css_inputfifo.h`, `sh_css_stream_format.h`.
- Hardware access: `ia_css_device_access.h`, `device_access.h`, `mmu_device.h`, `ia_css_mmu_private.h`, `dma.h`, `irq.h`, `sp.h`, `isp.h`, `gp_device.h`, GPIO headers, `gdc_device.h`, and `timed_ctrl.h`.
- Debug and metrics: `ia_css_debug.h`, `ia_css_debug_pipe.h`, `ia_css_timer.h`, `tag.h`, `assert_support.h`, `math_support.h`, and `sw_event_global.h`.

Most operations are wrappers around lower-level helpers from these modules. The file assumes those helpers manage hardware register access, firmware blob layout, HMM memory, queue maps, binary descriptor matching, frame allocation, pipeline stage allocation, and SP host-to-firmware event protocols.

## Integration Points

- Driver-facing integration is through the exported `ia_css_*` stream, pipe, firmware, init, interrupt, queue, and event functions. The surrounding AtomISP PCI driver calls these to configure sensor streams and process V4L2 buffers.
- Firmware integration is through `sh_css_load_firmware()`, `ia_css_binary_find()`, `ia_css_spctrl_load_fw()`, `sh_css_sp_init_pipeline()`, host-to-SP commands, SP software events, and SP queue mappings.
- Hardware integration includes MMU base programming, DMA burst sizing, GPIO flash pin setup, IRQ channel enablement/translation, MIPI/CSI RX setup, ISP/SP start/stop state polling, and input-system virtual stream construction.
- Pipeline integration uses `ia_css_pipeline_*` to build host-side stage graphs, map pipe numbers to SP thread IDs, assign queue IDs to frame descriptors, and request/observe pipeline stop.
- Buffer integration uses HMM vbuf resource manager handles plus queue IDs returned by `ia_css_query_internal_queue_id()`. Correct buffer lifecycle depends on `ia_css_pipe_enqueue_buffer()` and `ia_css_pipe_dequeue_buffer()` maintaining matching `hmm_buffer_record` entries.
- Save/restore integration depends on stream seeds in `my_css_save`; stream creation and destruction update this state only in working mode.

## Risks

- The file is a high-coupling control hub with many global states (`my_css`, `my_css_save`, `sh_css_sp_group`, HMM records, queue maps). Ordering bugs are likely if initialization, SP start, stream creation, queue mapping, and input-network configuration are changed independently.
- ISP2400 and ISP2401 behavior is interleaved behind `IS_ISP2401` checks. Small changes can accidentally alter only one hardware generation or break assumptions about online versus buffered-sensor modes.
- Error paths are uneven. Several allocation sequences allocate arrays or binary descriptors before later failures; some paths free partial state immediately, while others rely on stream/pipe destruction or binary unload cleanup.
- Hidden internal copy pipes for continuous preview/video are created and destroyed through side references. The stream/pipe lifecycle requires `ia_css_stream_destroy()` before `ia_css_pipe_destroy()`, and missed internal references can leave stale stream pointers or leaked frames.
- Queue buffer safety depends on `hmm_buffer_record` capacity and exact type/address matching. Exhaustion returns `-EINVAL`, and stale or mismatched records make dequeue fail after the SP has produced an address.
- Event decoding relies on the host event enum matching SP-side event enums and event handler tables. The file explicitly warns that multiple enum/table definitions must remain synchronized.
- Many paths rely on `assert()` plus public error returns. In kernel builds where assertions are compiled differently, invalid state may produce divergent behavior.
- Stream destruction for ISP2401 reuses loop variable `i` in nested loops while iterating streams and virtual streams; this pattern is fragile and can make maintenance risky.
- SP start/stop wait loops are busy `udelay()` loops with fixed timeout constants. Firmware hangs become long blocking waits and warning/error paths rather than recoverable state transitions.

## Test and Build Signals

- There are no local unit tests in this file. Practical validation signals are kernel build coverage for the AtomISP staging driver, successful firmware loading, successful CSS init/uninit, SP start/stop without timeout warnings, and runtime camera streaming through preview, video, capture, copy, and YUVPP paths.
- Build-sensitive areas include the broad include surface, public `ia_css_*` prototypes expected by other AtomISP files, enum/table synchronization with SP firmware headers, and ISP2400/ISP2401 conditional code.
- Runtime smoke signals include:
  - `ia_css_load_firmware()` returns 0 and `ia_css_binary_init_infos()` succeeds.
  - `ia_css_init()` returns 0, `sh_css_hrt_system_is_idle()` is true, and `ia_css_isys_init()` succeeds.
  - `ia_css_start_sp()` reaches `IA_CSS_SP_SW_INITIALIZED` before `SP_START_TIMEOUT_US`.
  - `ia_css_stream_create()` successfully loads binaries, maps SP threads, maps queues, and creates host pipeline structures.
  - `ia_css_stream_start()` configures the input network and posts start events without `-EINVAL` or `-EBUSY`.
  - `ia_css_pipe_enqueue_buffer()` and `ia_css_pipe_dequeue_buffer()` round-trip each buffer type without HMM record validation failures.
  - `ia_css_dequeue_psys_event()` and `ia_css_dequeue_isys_event()` return expected frame/stat/EOF events.
  - `ia_css_stream_stop()` reaches `ia_css_stream_has_stopped() == true`, and `ia_css_stop_sp()` terminates without SP/ISP idle timeout warnings.
