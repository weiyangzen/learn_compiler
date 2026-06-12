# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_cmd.c

## Purpose

`atomisp_cmd.c` is the main command/control implementation for the AtomISP PCI camera driver. It bridges V4L2-facing operations, sensor subdevice negotiation, media-link setup, interrupt handling, videobuf2 buffer completion, CSS parameter updates, and low-level ISP/CSS control calls. The file is not a standalone module: it is the behavioral body behind many declarations in `atomisp_cmd.h`, using common format metadata from `atomisp_common.h` and the CSS adapter functions declared in `atomisp_compat.h`.

## Important APIs and Data Structures

- `struct atomisp_device`, `struct atomisp_sub_device`, and `struct atomisp_video_pipe` are the central state holders passed through almost every API. This file reads and mutates fields such as `isp->asd`, `asd->params`, stream state, sensor input selection, CSS stream environments, and video pipe queues.
- `struct atomisp_css_params` and `struct atomisp_css_params_with_list` carry global and per-frame ISP parameter updates. `atomisp_apply_css_parameters()`, `atomisp_set_parameters()`, `atomisp_makeup_css_parameters()`, and the `atomisp_cp_*()` helpers copy user/kernel parameter blocks into CSS-owned forms.
- `struct atomisp_format_bridge` is consumed by `atomisp_try_fmt()`, `atomisp_set_fmt()`, `atomisp_fill_pix_format()`, and CSS output configuration to translate V4L2 pixel formats to media-bus codes and `ia_css_frame_format` values.
- CSS buffer wrappers such as `struct atomisp_css_buffer`, `struct atomisp_s3a_buf`, `struct atomisp_dis_buf`, `struct atomisp_metadata_buf`, and `struct ia_css_frame` are handled by `atomisp_buf_done()`, `atomisp_buffer_done()`, `atomisp_flush_video_pipe()`, and stats/metadata ready paths.
- Public control APIs include feature toggles and config accessors such as `atomisp_gdc_cac()`, `atomisp_low_light()`, `atomisp_xnr()`, `atomisp_nr()`, `atomisp_tnr()`, `atomisp_black_level()`, `atomisp_ee()`, `atomisp_gamma()`, `atomisp_ctc()`, `atomisp_color_effect()`, `atomisp_digital_zoom()`, `atomisp_3a_stat()`, and DIS/DVS helpers.
- Hardware/IRQ APIs include `atomisp_msi_irq_init()`, `atomisp_msi_irq_uninit()`, `atomisp_isr()`, `atomisp_isr_thread()`, `atomisp_reset()`, `atomisp_assert_recovery_work()`, and `atomisp_freq_scaling()`.

## Control Flow

Interrupt flow starts in `atomisp_isr()`, which locks `isp->lock`, translates CSS IRQ info, clears PCI interrupt state, emits SOF/EOF events, logs and clears CSI receiver errors, and wakes the threaded handler for CSS events that need deeper processing. `atomisp_isr_thread()` checks streaming state and then delegates event draining to `atomisp_css_isr_thread()` under `isp->mutex`. CSS assert recovery runs through `atomisp_assert_recovery_work()`: stop streaming, stop the sensor, clear CSS counters, stop CSS, notify userspace of reset, reset/power-cycle the ISP, recreate streams, restart CSS, reconfigure CSI, flush/recover queues, and restart the sensor.

Buffer completion is centralized in `atomisp_buf_done()`. It dequeues one CSS buffer by stream, pipe, and buffer type, moves stats/metadata buffers from in-CSS lists to ready lists, emits readiness events, or completes video frames through `atomisp_buffer_done()`. Video frames also release matching per-frame parameter blocks and may trigger pending global parameter application. `atomisp_handle_parameter_and_buffer()` pairs queued per-frame parameters with waiting video buffers by `isp_config_id`, moves matched frames to the active queue, and then queues buffers to CSS.

Parameter control follows a copy, mark, apply pattern. Small feature setters update `asd->params.css_param`, set pointers in `asd->params.config`, and raise `css_update_params_needed`. Larger user updates enter through `atomisp_set_parameters()`, which can either update the global `asd->params.css_param` or allocate a per-frame parameter object. `atomisp_cp_general_isp_parameters()`, `atomisp_cp_lsc_table()`, `atomisp_css_cp_dvs2_coefs()`, `atomisp_cp_dvs_6axis_config()`, and `atomisp_cp_morph_table()` perform validation, allocation, and copy-from-user/copy-from-kernel handling.

Format negotiation starts with `atomisp_try_fmt()`, which normalizes unsupported or raw formats, asks the selected sensor for a try format including padding, clamps dimensions to ISP constraints, and fills V4L2 layout fields. `atomisp_set_fmt()` then checks pipe state, stores bridge formats on the pipe/subdev pads, computes padding and DVS envelope, sets sensor/CSI formats via `atomisp_set_fmt_to_snr()`, chooses copy mode, updates source compose rectangles, configures CSS output/viewfinder/pipe mode via `atomisp_set_fmt_to_isp()`, and finalizes `pipe->pix`.

Input selection and sensor setup are handled by `atomisp_s_sensor_power()`, `atomisp_select_input()`, `atomisp_setup_input_links()`, and `atomisp_set_sensor_crop_and_fmt()`. The latter powers older sensors for active format changes, applies centered crop when supported, sets sensor and optional sensor-ISP formats, and propagates active format to the CSI port.

## Dependencies

This file depends on kernel subsystems for PCI config access, interrupts, runtime PM, media controller links, V4L2 controls/events/subdev APIs, videobuf2, locking, user copies, and memory allocation. It directly uses AtomISP internal headers for device structures, subdev helpers, format tables, DFS tables, registers, ioctl-facing structures, and tracing. CSS interaction is extensive: the file calls CSS adapter functions from `atomisp_compat.h`, low-level CSS functions such as `ia_css_*`, HMM memory routines, SP/IRQ helpers, and firmware/runtime structures.

Within the listed files, `atomisp_cmd.c` implements many prototypes from `atomisp_cmd.h`, consumes `struct atomisp_format_bridge` and constants from `atomisp_common.h`, and relies on `atomisp_compat.h` declarations for CSS queueing, stream setup, frame-info queries, parameter setters/getters, and allocation/free helpers.

## Integration Points

- V4L2 userspace integration: events are queued with `v4l2_event_queue()`, controls may be forwarded to the sensor with `v4l2_s_ctrl()`, and ioctl helpers can call the exported command APIs from `atomisp_cmd.h`.
- Media graph integration: `atomisp_setup_input_links()` directly updates CSI-to-ISP media link flags for the selected input.
- Sensor integration: format negotiation, crop selection, power control, frame interval lookup, and stream stop/start all call V4L2 subdev operations on the selected sensor or CSI remote source.
- CSS/firmware integration: stream creation, pipe configuration, output frame info, ISP parameter updates, stats buffers, IRQ translation, DVS/DIS state, and raw exposure-id capture/unlock are delegated to CSS adapter APIs.
- Buffer integration: completed CSS frames are returned to vb2 through `vb2_buffer_done()`, with timestamps, field, sequence, and payload size filled from pipe/subdevice state.

## Risks

- Concurrency is delicate. ISR paths use `isp->lock`, buffer queues use `pipe->irq_lock`, most CSS state transitions require `isp->mutex`, and several functions assert lock ownership. Calling exported functions without the expected lock can corrupt queues or race streaming state.
- User-pointer copying is broad and partly shape-dependent. Shading, morph, DVS2, and DVS 6-axis tables allocate CSS memory based on user-provided dimensions and copy nested pointers; validation gaps can become memory safety or resource-leak risks.
- Format negotiation has hardware-specific branches for ISP2401, copy mode, raw formats, DVS envelopes, padding, and bayer order. A small mismatch can produce sensor/CSS disagreement, bad frame sizes, or ISP timeouts.
- Recovery flow power-cycles and recreates CSS state while trying to preserve/requeue user buffers and per-frame parameters. Partial failure can leave streaming false, queues flushed as errors, or sensor state inconsistent.
- Several paths use legacy or TODO-marked assumptions, including fixed DVS filter values, RAW format restrictions, and comments about CSS bugs or firmware limitations.

## Test/Build Signals

- Compile coverage should exercise this file with the AtomISP staging driver enabled, because it touches many external CSS and media APIs and is sensitive to structure/prototype drift.
- Runtime signals include successful MSI IRQ init/uninit, SOF/EOF V4L2 events, clean `atomisp_css_irq_translate()` handling, and no CSI receiver error logs during streaming.
- Buffer tests should verify that output, viewfinder, 3A, DIS, and metadata buffers move from in-CSS lists to ready/done lists and that vb2 buffers complete with expected sequence and payload values.
- Format tests should cover preview, video, still capture, copy mode, DVS enabled/disabled, sensor crop/binning support, unsupported format fallback, and padding calculations.
- Parameter tests should cover global and per-frame `atomisp_set_parameters()`, table replacement/freeing, DVS grid mismatch returning `-EAGAIN`, user-copy failure returning `-EFAULT`, and queue recovery after assert reset.
