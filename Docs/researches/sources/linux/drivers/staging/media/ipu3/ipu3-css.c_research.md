# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css.c

## Purpose

`ipu3-css.c` is the core IPU3 Camera Sub System driver logic for format negotiation, firmware/hardware startup, pipeline construction, buffer queueing, parameter queueing, interrupt acknowledgement, and cleanup. It sits between V4L2-facing driver code, firmware ABI structures, DMA/IOMMU mapping helpers, and CSS hardware registers.

## Important APIs/Data Structures

- Public lifecycle APIs: `imgu_css_init()`, `imgu_css_cleanup()`, `imgu_css_start_streaming()`, and `imgu_css_stop_streaming()`.
- Format APIs: `imgu_css_fmt_try()`, `imgu_css_fmt_set()`, and `imgu_css_meta_fmt_set()`.
- Buffer APIs: `imgu_css_buf_queue()`, `imgu_css_buf_dequeue()`, `imgu_css_queue_empty()`, `imgu_css_pipe_queue_empty()`, and `imgu_css_is_streaming()`.
- Hardware APIs: `imgu_css_set_powerup()`, `imgu_css_set_powerdown()`, and `imgu_css_irq_ack()`.
- Parameter API: `imgu_css_set_parameters()`.
- Static `imgu_css_formats[]` maps V4L2 pixel formats to firmware frame formats, color spaces, Bayer order, width alignment, chroma decimation, and queue eligibility.
- Static `imgu_css_queues[]` maps CSS queues to firmware ABI queue IDs and payload address offsets.

## Control Flow

Initialization stores device/register context, initializes per-pipe queues, allocates common firmware-visible maps via `imgu_css_map_init()`, allocates the SP group, and initializes firmware metadata through `imgu_css_fw_init()`.

Format setup begins in `imgu_css_fmt_try()`. It initializes candidate queues, normalizes rectangles and formats, derives envelope size, calls `imgu_css_find_binary()` to select a firmware binary that supports the requested geometry and formats, and writes adjusted formats/rectangles back. `imgu_css_fmt_set()` then commits the validated queue and rectangle state into the selected pipe.

Streaming starts by resizing binary-specific allocations with `imgu_css_binary_setup()`, initializing CSS hardware, booting firmware through `imgu_css_hw_start()`, creating pipeline ABI structures with `imgu_css_pipeline_init()`, enabling interrupts, submitting default parameters, clearing stale queue data, and sending START_STREAM events. Stop sends STOP_STREAM events, halts firmware/hardware, cleans pipeline pools, and marks queued host buffers failed.

Buffer queueing writes an `imgu_abi_buffer` into a per-queue ABI buffer slot, stores the client DMA address at the ABI payload offset, links the host buffer to the CSS queue list, queues the ABI buffer address to firmware, and sends a BUFFER_ENQUEUED event. Dequeue reads firmware events, maps completion event types back to CSS queues, dequeues the firmware buffer address, sends BUFFER_DEQUEUED, validates the expected host buffer, marks it done, and removes it from the list.

Parameter submission allocates fresh pool entries as needed, calls the builders in `ipu3-css-params.c`, writes a `struct imgu_abi_parameter_set_info`, queues it to firmware queue A, and drains old parameter queue completions.

## Dependencies

This file depends on hardware register definitions and device state from `ipu3.h`, firmware parsing/helpers from `ipu3-css-fw.h`, parameter generation from `ipu3-css-params.h`, DMA mapping from `ipu3-dmamap.h`, pool helpers from `ipu3-css-pool.h`, and default tables from `ipu3-tables.h`.

It uses kernel I/O primitives, polling, spinlocks, list management, V4L2 media formats, firmware ABI structures, and the IPU3 MMU-backed DMA map abstraction.

## Integration Points

The file is the main integration point for the listed subset. It allocates `struct imgu_css_map` buffers via `ipu3-dmamap.c`, stores them in structures from `ipu3-css.h`, manages circular parameter pools from `ipu3-css-pool.c`, and delegates parameter content generation to `ipu3-css-params.c`.

Externally, higher-level V4L2/video-node code can use the declared CSS APIs to negotiate formats, queue video/statistics/parameter buffers, start or stop streaming, and service interrupts.

## Risks

Firmware ABI offsets and register sequences are tightly coupled to the loaded firmware. A mismatch can cause `-EPROTO`, startup failure, bad queue addresses, or firmware assertions.

`imgu_css_queue_empty()` initializes `ret` to `false` and then uses `ret &= ...`, which means it always returns false. That looks like a logic bug unless callers intentionally ignore it.

Several resource allocation paths in `imgu_css_map_init()` return immediately on failure without locally freeing allocations already made in that helper; the outer `imgu_css_init()` cleanup path handles failures after the call returns, but failures inside allocation loops need careful leak review.

Queue operations mix firmware queue state and host linked lists. If firmware returns unexpected events or addresses, the code intentionally converts this to `-EIO`; robust interrupt-drain behavior is important after errors.

## Test/Build Signals

Build signals include successful compilation with the IPU3 staging media driver and firmware ABI headers. Runtime signals include successful power-up/down, firmware bootloader state reaching OK, SP states reaching initialized/terminated, no stream monitor errors, valid format try/set across RAW10 inputs and NV12 outputs, successful default parameter submission, frame completion events for input/output/VF/stat queues, and clean stop without queued-buffer leaks.

Stress tests should cover repeated start/stop, two enabled pipes, queue-full paths returning `-EBUSY`, firmware warnings/assert events, and format requests near minimum/maximum dimensions.
