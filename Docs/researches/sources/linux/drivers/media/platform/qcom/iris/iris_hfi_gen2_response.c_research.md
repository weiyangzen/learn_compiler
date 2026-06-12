# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen2_response.c

## Purpose
`iris_hfi_gen2_response.c` decodes gen2 firmware responses from message/debug queues. It validates header/packet envelopes, dispatches system/session/property/info/error/buffer responses, updates instance format and source-change state, completes buffers, and handles watchdog/system errors.

## Important APIs/data structures
The file exports `iris_hfi_gen2_response_ops_init()`. Internals use range-dispatch tables (`iris_hfi_gen2_core_hfi_range`, `iris_hfi_gen2_inst_hfi_range`), buffer handlers, `struct iris_hfi_header`, `struct iris_hfi_packet`, `struct iris_hfi_buffer`, `struct iris_inst_hfi_gen2`, `struct hfi_subscription_params`, V4L2 m2m queues, and core/instance state helpers.

## Control flow
The response handler first checks the VPU watchdog, then drains message packets. Header validation checks total packet size and each contained packet. System responses dispatch errors, properties such as image version, and init completion. Session responses find the instance, clear frame-info state, pre-seed source-change params for settings-change packets, then iterate range handlers for session errors, information, properties, and commands. Buffer command responses mark input/output/internal buffers dequeued or released; a final dequeue pass completes user buffers. Source-change handling reads subscription params into V4L2 formats, crop, colorspace, profile/level/tier, min-buffer counts, and AV1 caps, then notifies decoder source change.

## Dependencies
It depends on V4L2 m2m, `iris_hfi_gen2.h`, `iris_hfi_gen2_defines.h`, `iris_hfi_gen2_packet.h`, `iris_vdec.h`, `iris_vpu_buffer.h`, `iris_vpu_common.h`, buffer helpers, and common color conversion helpers.

## Integration points
IRQ handling calls this through `core->hfi_response_ops`. Gen2 command waits and stream state transitions depend on completions and sub-state updates here. Buffer completion flows into `iris_vb2_buffer_done()`, and source-change flows into decoder event handling.

## Risks
Packet validation failure escalates to system error. Buffer matching requires index, address, and offset for output buffers; mismatch causes instance error. `iris_hfi_gen2_is_valid_hfi_port()` treats `HFI_PORT_NONE` specially for persist buffers, so port/type validation must match command-side routing. Source-change subscription state must be initialized before firmware reports settings changes.

## Test/build signals
Signals include system init completion, image-version parsing, watchdog fatal handling, session close/stop completion, drain and PSC last flags, buffer completions for input/output/internal release, source-change V4L2 events, min-buffer control updates, and debug queue logs.
