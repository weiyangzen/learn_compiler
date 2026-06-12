# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.c

## Purpose
Provides a shared wait helper for codec instance interrupt completion. It abstracts decoder and encoder context layouts enough to wait on the per-hardware waitqueue and clear interrupt condition/type fields.

## Important APIs/Data Structures
Exports `mtk_vcodec_wait_for_done_ctx(void *priv, int command, unsigned int timeout_ms, unsigned int hw_id)`.

## Control Flow
The helper reads the instance type from the beginning of the private context, extracts context ID, type, interrupt condition/type arrays, waitqueue array, and platform device from decoder or encoder context, waits for `ctx_int_cond[hw_id]` with timeout, reports timeout or signal interruption, clears condition and type, and returns 0 or -1-style failure status.

## Dependencies
Uses Linux waitqueue and errno APIs, decoder and encoder private headers, and `mtk_vcodec_intr.h`. It depends on the first field of both context types being compatible with `enum mtk_instance_type`.

## Integration Points
Codec hardware and firmware interface code calls this after enabling hardware and kicking decode/encode commands. IRQ handlers set condition/type and wake queues via decoder helpers such as `wake_up_dec_ctx`.

## Risks
Generic `void *priv` plus first-field type inspection is fragile. The helper returns `-1` rather than standard errno for timeout/interruption. It assumes `hw_id` indexes valid condition, type, and queue arrays.

## Test/Build Signals
Runtime signals include no timeout logs for valid decode/encode jobs, expected command and context IDs in timeout diagnostics, and condition/type arrays reset after each wait.
