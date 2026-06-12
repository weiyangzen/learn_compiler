# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-gen1.c

## Purpose

This file implements the common VFE generation-1 streaming and interrupt helpers for older Qualcomm CAMSS VFE hardware. It sits below the V4L2 subdevice/video layers and above register-specific `vfe_hw_ops_gen1` callbacks, translating VFE line streaming into write-master allocation, ping/pong buffer programming, frame-drop control, halt handling, and ISR-driven buffer completion.

## Important APIs/Data Structures

- `vfe_gen1_enable()` and `vfe_gen1_disable()` are the generation-1 line streaming entry points used through `struct vfe_hw_ops`.
- `vfe_gen1_halt()` issues `ops_gen1->halt_request()` and waits on `vfe->halt_complete`.
- `vfe_get_output()` reserves write masters in `vfe->wm_output_map`, chooses one or two WMs from the active V4L2 pixel format, and transitions `struct vfe_output` to `VFE_OUTPUT_RESERVED`.
- `vfe_enable_output()` initializes `struct vfe_output` state, consumes up to two pending `struct camss_buffer` objects, programs ping/pong addresses, and configures either RDI frame-based output or PIX line-based output.
- `vfe_queue_buffer()` is exposed through `vfe_video_ops_gen1` and feeds vb2 buffers into the VFE output state machine.
- `vfe_isr_ops_gen1` wires reset, halt, SOF, register-update, composite-done, and write-master-done interrupt callbacks to shared and gen1-local handlers.
- `vfe_word_per_line()` provides packed word-count calculation for a small set of YUV formats.

The central data structure is `struct vfe_output`, especially `buf[2]`, `pending_bufs`, `state`, `drop_update_idx`, `sequence`, `last_buffer`, `gen1.active_buf`, and `gen1.wait_sof`.

## Control Flow

On stream enable, `vfe_gen1_enable()` takes `stream_lock`, enables common IRQs and the bus write interface on the first stream, increments `stream_count`, reserves WMs with `vfe_get_output()`, then calls `vfe_enable_output()`. Output enable clears pending register updates, pulls initial pending buffers, sets frame-drop patterns according to available buffers and sensor skip-frame count, programs ping/pong DMA addresses, configures RDI or PIX-specific hardware callbacks, and finally triggers a hardware register update.

Buffer queueing is state dependent. In `VFE_OUTPUT_IDLE`, a new buffer is directly programmed as the first capture buffer. In `VFE_OUTPUT_SINGLE`, a new buffer can fill the inactive ping/pong slot and move the output to continuous capture. In `VFE_OUTPUT_CONTINUOUS` or unexpected states, the buffer is appended to `pending_bufs`.

Interrupt flow is split by event type. SOF completes disable waits when `wait_sof` is set. Register-update IRQs clear the hardware update bit, complete explicit disable waits, and, when stopping, release the final held buffer and restart capture if queued buffers arrived while stopping. WM-done IRQs read ping/pong status, mark the non-active buffer complete, advance `sequence`, fetch a replacement pending buffer, program the next ping or pong address, and either return the completed vb2 buffer immediately or hold it as `last_buffer` until the hardware reaches idle.

Disable waits for the next SOF, disables WMs, requests a register update, waits for the update completion, tears down RDI or PIX routing, optionally waits for CAMIF stop, releases WMs, and disables the bus write interface when the last stream stops.

## Dependencies

This file depends on shared CAMSS/VFE types from `camss.h`, `camss-vfe.h`, and `camss-vfe-gen1.h`, V4L2 pixel format identifiers, vb2 buffer completion, Linux completions, spinlocks, and device logging. Hardware register operations are intentionally indirected through `vfe->ops_gen1` and `vfe->res->hw_ops`, so register layout details remain in generation-specific files outside this subset.

## Integration Points

`vfe_video_ops_gen1` is installed by gen1 hardware implementations so `camss-video.c` can queue and flush buffers without knowing the hardware generation. `vfe_isr_ops_gen1` is copied into `struct vfe_device` by generation-specific subdev init paths and is called by concrete VFE interrupt handlers. Shared helpers from `camss-vfe.c` provide WM reservation, pending-buffer lists, reset ack, composite-done handling, output release, and buffer flushing. Sensor skip-frame information is obtained through the upstream media graph via `camss_find_sensor_pad()`.

## Risks

The ping/pong state machine is sensitive to interrupt ordering and buffer starvation. Timeouts during SOF or register-update waits are logged but disable still proceeds, so hardware state can diverge after a stuck pipeline. Frame-drop programming relies on toggling the drop period between two values to make updates valid on the next frame. PIX paths assume the callback set correctly handles multi-plane line-based WMs; mismatched `wm_num`, pixel format, or xbar programming can corrupt output. The `active_buf` mismatch check is compiled with `&& 0`, so it is effectively disabled.

## Test/Build Signals

Compile coverage requires gen1 CAMSS variants whose hardware ops use these helpers. Runtime signals include successful stream-on/off for RDI and PIX lines, absence of `VFE sof timeout`, `VFE reg update timeout`, `Missing ready buf`, and `wm done for unmapped index` logs, correct vb2 sequence/timestamp progression, and successful buffer completion when queued buffers are exhausted and restarted.
