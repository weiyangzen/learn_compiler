# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-480.c

## Purpose
This file implements Titan/VFE 480 hardware operations for SM8250-style full and lite VFE blocks. It focuses on RDI bus-client capture with hardware-specific differences between lite and non-lite register bases.

## Important APIs/Data Structures
The exported table is `vfe_ops_480`. Helper macros compute top IRQ, reset, register-update, and bus register offsets using `vfe_is_lite(vfe)`. `RDI_WM(n)` maps logical RDI index to the hardware write master, and `RDI_COMP_GROUP(n)` maps RDI index to completion groups. `vfe_video_ops_480` uses v2 queue/flush operations.

## Control Flow
`vfe_global_reset()` enables reset ack IRQ and issues hardware/register reset. `vfe_wm_start()` maps logical RDI to hardware WM, disables bus input clock gating, configures frame increment, burst, image config, packer, no frame drops, one IRQ per frame, and MIPI RAW mode. `vfe_enable_irq()` enables top reset/bus IRQs and builds a bus IRQ mask from reserved/on output lines. The ISR clears top status, handles reset ack, then on bus-top IRQ clears bus status, handles RDI register-update bits, and calls `vfe_buf_done()` for completion-group bits. Halt, violation read, and `vfe_buf_done_480()` are currently no-ops or delegated through common disable/output paths.

## Dependencies
The file depends on common CAMSS/VFE v2 helpers, Linux interrupt/MMIO/iopoll APIs, and `vfe_is_lite()` from shared VFE state. It uses `vfe_enable_v2()`, `vfe_disable()`, `vfe_queue_buffer_v2()`, `vfe_flush_buffers()`, PM-domain helpers, and reset-ack handling.

## Integration Points
SoC resource tables bind this as `vfe_ops_480`. The common VFE core manages line state, output reservations, and buffer queues, while this file supplies hardware register programming and IRQ decode for v480 full/lite variants.

## Risks
The code has separate offset and bit definitions for lite and full blocks, so incorrect `vfe_is_lite()` resource data will program the wrong registers. `vfe_buf_done_480()` is a no-op even though the ISR also calls common `vfe_buf_done()` directly, which can be confusing for callers expecting the ops callback to be meaningful. IRQ mask building depends on output states being updated before enabling IRQs.

## Test/Build Signals
Runtime signals include reset ack, RDI register-update completion, buffer completion for all active RDI lines, correct behavior on both lite and full instances, and absence of silent stalls after IRQ-mask updates. Build coverage should catch ops-table and helper signature mismatches.
