# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-stats.c

## Purpose

`rkisp1-stats.c` implements the RKISP1 statistics metadata capture device. It exposes a V4L2 metadata-capture video node that returns 3A and ISP measurement results to userspace: AWB, auto-exposure, autofocus, histogram, and measured black-level values.

The file owns the stats VB2 queue, handles buffer lifecycle, reads measurement registers during ISP interrupts, fills `struct rkisp1_stat_buffer`, and completes buffers back to userspace.

## Important APIs/Data Structures

- `rkisp1_stats_ioctl` exposes metadata capture ioctls, queue operations, stream control, capability reporting, and event subscription.
- `rkisp1_stats_fops` wires the video node to VB2 mmap, poll, ioctl, open, and release helpers.
- `rkisp1_stats_vb2_ops` defines queue setup, buffer queueing, buffer preparation, and stop-streaming cleanup.
- `struct rkisp1_stats_ops` instances choose v10 or v12 register readers for AWB, AEC, and histogram measurements.
- `rkisp1_stats_send_measurement()` is the central ISR-side buffer fill path.
- Public entry points are `rkisp1_stats_register()`, `rkisp1_stats_unregister()`, and `rkisp1_stats_isr()`.

## Control Flow

- Registration in `rkisp1_stats_register()` initializes locks and the stats buffer list, configures a `V4L2_BUF_TYPE_META_CAPTURE` queue, sets video device capabilities, initializes the metadata format, chooses v10/v12 stats ops, creates one sink media pad, and registers the video node.
- Format ioctls expose a single metadata format, `V4L2_META_FMT_RK_ISP1_STAT_3A`, with buffer size `sizeof(struct rkisp1_stat_buffer)`.
- Queue setup clamps requested buffers to two through eight and requires one plane sized for `struct rkisp1_stat_buffer`.
- `buf_queue` links empty stats buffers to `stats->stat` under `stats->lock`.
- On stop streaming, queued buffers are removed and completed with `VB2_BUF_STATE_ERROR`.
- `rkisp1_stats_isr()` clears measurement interrupts, checks for still-pending masked measurement bits as an error signal, and calls `rkisp1_stats_send_measurement()` when the raw interrupt status contains measurement events.
- `rkisp1_stats_send_measurement()` takes one queued buffer, reads only the measurements indicated by the interrupt bits, stamps frame sequence and timestamp, sets the payload size, and completes the buffer.

## Dependencies

- Depends on V4L2 metadata capture and videobuf2 vmalloc infrastructure.
- Depends on `rkisp1-common.h` for device structures, stats masks, register accessors, Bayer register swapping, debug counters, and measurement buffer definitions.
- Depends on register macros from `rkisp1-regs.h` for interrupt bits, measurement register addresses, and packed field extraction helpers.
- Uses spinlocks and list operations because buffers are consumed from interrupt context.

## Integration Points

- Userspace receives stats through the `rkisp1_stats` metadata capture video node.
- `rkisp1-params.c` configures the measurement engines whose results this file later reads.
- The ISP interrupt handler calls `rkisp1_stats_isr()` with raw ISP interrupt status.
- BLS measurements are mapped through `rkisp1_bls_swap_regs()` using the ISP sink Bayer pattern, matching the color-channel ordering used by params programming.
- The filled buffer sequence is taken from `rkisp1->isp.frame_sequence`, aligning stats with frame processing.

## Risks

- Measurement reads happen under the stats spinlock and in interrupt context. Expensive operations or sleeping calls would be unsafe here.
- The comments note possible concurrent access concerns around measurement registers. Any new reader must respect ISR timing and hardware clear behavior.
- V10 and V12 layouts differ for AWB, AEC, and histogram. Incorrect ops selection would corrupt userspace-visible statistics.
- If no empty stats buffer is queued, a measurement event is silently dropped. Userspace must keep the queue fed.
- `rkisp1_stats_send_measurement()` sets `meas_type` bits for measurements it reads, but it depends on buffer contents being suitable for reuse. Consumers should not assume fields for absent measurements are freshly written.
- Stop-streaming cleanup loops up to the maximum buffer count, so invariants around queue length and clamping matter.

## Test/Build Signals

- Compile coverage checks metadata format symbols, stats buffer layout, and register macros for both hardware versions.
- V4L2 tests should enumerate the metadata-capture format, request buffers, validate required plane size, stream on/off, and confirm queued buffers complete.
- Runtime signals include increasing frame sequences, monotonic timestamps, expected `meas_type` flags after AWB/AEC/AFM/HST interrupts, and no growth in `rkisp1->debug.stats_error`.
- Hardware-version tests should compare v10 and v12 histogram/AEC extraction because packing differs substantially.
- Buffer starvation tests should confirm that missing queued stats buffers drop measurements without destabilizing the driver.
