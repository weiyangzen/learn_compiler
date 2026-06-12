# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_compat.h

## Purpose

`atomisp_compat.h` declares the AtomISP CSS compatibility layer. It is the adapter contract between higher-level driver code and the underlying CSS/firmware APIs: initialization, IRQ translation, buffer queue/dequeue, statistics allocation, input-system configuration, stream/pipe setup, output frame-info queries, ISP parameter get/set helpers, table allocation/freeing, and CSS ISR processing.

## Important APIs and Data Structures

- `struct atomisp_metadata_buf` wraps CSS metadata ownership with `struct ia_css_metadata *metadata`, a virtual pointer `md_vptr`, and a `list_head` for driver queues.
- Lifecycle APIs: `atomisp_css_init()`, `atomisp_css_uninit()`, and `atomisp_css_init_struct()` manage CSS setup and per-subdevice defaults.
- IRQ APIs: `atomisp_css_irq_translate()`, `atomisp_css_rx_get_irq_info()`, `atomisp_css_rx_clear_irq_info()`, `atomisp_css_irq_enable()`, `atomisp_css_isr_thread()`, and `atomisp_css_valid_sof()` expose CSS interrupt handling to the command layer.
- Buffer APIs: `atomisp_q_video_buffer_to_css()`, `atomisp_q_s3a_buffer_to_css()`, `atomisp_q_metadata_buffer_to_css()`, `atomisp_q_dis_buffer_to_css()`, `atomisp_css_queue_buffer()`, and `atomisp_css_dequeue_buffer()` define all CSS buffer ingress/egress paths.
- Stats/metadata allocation APIs: `atomisp_css_allocate_stat_buffers()`, `atomisp_css_free_stat_buffers()`, `atomisp_css_free_3a_buffer()`, `atomisp_css_free_dis_buffer()`, `atomisp_css_free_metadata_buffer()`, `atomisp_alloc_3a_output_buf()`, `atomisp_alloc_dis_coef_buf()`, `atomisp_alloc_metadata_output_buf()`, and `atomisp_free_metadata_output_buf()`.
- Input-system APIs: declarations configure ISYS resolution, link validity, format, default config, two-stream modes, effective resolution, binning, bayer order, input mode, two-pixels-per-clock, MIPI port settings, and online capture/preview behavior.
- Pipe/output APIs: declarations create/destroy streams, start/stop CSS, configure copy/preview/capture/video outputs and viewfinder outputs, configure post-processing inputs, and query output frame info.
- Parameter/table APIs: declarations get or set white balance, black level, bad-pixel, false-color, noise, edge, temporal noise, CTC, gamma, gamma correction, 3A, formats, zoom, shading tables, morph tables, DVS/DIS coefficients, DVS 6-axis state through related CSS calls, and capture XNR.

## Control Flow

This header has no implementation flow, but it defines the CSS calls used by `atomisp_cmd.c` flows. During initialization, command/device code initializes CSS and subdevice structures, creates streams, configures input and output pipes, and starts CSS. During streaming, IRQ translation and threaded CSS event processing lead to buffer dequeue and completion. During format changes, the command layer calls input-system setters, output configurators, and frame-info queries. During parameter updates, command code copies user data into driver-owned CSS parameter structures and then uses these declarations to apply tables, coefficients, zoom, and ISP config IDs.

Shutdown and recovery flows use `atomisp_css_stop()`, `atomisp_destroy_pipes_stream()`, free routines, and reinitialization/start calls. Resolution-change flow uses metadata/stat buffer free and reallocation APIs because grid and metadata sizes may change.

## Dependencies

The file includes `atomisp_compat_css20.h` and the AtomISP UAPI header, and it forward declares AtomISP device/subdevice, video device, and input stream ID types. Most prototypes use CSS types such as `struct ia_css_frame`, `struct ia_css_pipe`, `struct ia_css_stream`, `struct ia_css_frame_info`, `struct ia_css_shading_table`, `struct ia_css_morph_table`, `enum ia_css_pipe_id`, `enum ia_css_buffer_type`, `enum ia_css_irq_info`, `enum ia_css_frame_format`, and MIPI/input-format enums.

Within the listed subset, `atomisp_cmd.c` is the main consumer. `atomisp_common.h` includes this header before `ia_css.h`, coupling common definitions to CSS compatibility declarations.

## Integration Points

- Command-layer integration: nearly every high-level operation in `atomisp_cmd.c` delegates hardware/CSS details through this header.
- Buffer-queue integration: CSS queue/dequeue APIs are the boundary between vb2-owned frames/stats lists and firmware-owned processing.
- Format integration: output configuration and frame-info queries convert negotiated V4L2 dimensions/layout into CSS pipe state.
- Sensor/input integration: MIPI port, ISYS, bayer order, binning, and effective resolution setters connect sensor pad negotiation to CSS input expectations.
- Parameter integration: get/set/table APIs connect userspace controls and private parameter ioctls to CSS ISP configuration.

## Risks

- The compatibility layer is a wide ABI-like internal contract. Prototype drift or semantic changes can break command code at build time or, worse, at runtime through wrong pipe/stream/buffer IDs.
- Many APIs rely on matching `stream_id`, `pipe_id`, and `buf_type`. Mismatches can dequeue the wrong buffer or corrupt driver queue accounting.
- Allocation/free ownership is split between command code and CSS helpers. Callers must free shading, morph, DVS, stats, and metadata allocations with the matching CSS helper.
- Hardware-generation differences are mostly handled by implementation and `IS_ISP2401` branches in callers; incorrect assumptions can configure incompatible ISYS or pipe behavior.
- Several APIs return `int` but some setters are `void`; command code cannot always detect CSS failure directly.

## Test/Build Signals

- Build success checks that CSS20 compatibility types and all AtomISP command-layer calls agree on prototypes.
- Runtime streaming should validate CSS init/start/stop, IRQ translation, event draining, and queue/dequeue behavior under preview, video, capture, and copy modes.
- Format tests should verify output/viewfinder frame info after configure calls for each pipe type.
- Parameter tests should verify CSS getter/setter round trips for common controls and correct allocation/free behavior for shading, morph, DVS2, and metadata/stat buffers.
