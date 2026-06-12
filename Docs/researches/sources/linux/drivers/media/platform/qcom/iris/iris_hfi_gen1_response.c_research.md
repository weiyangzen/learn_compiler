# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen1_response.c

## Purpose
`iris_hfi_gen1_response.c` decodes gen1 firmware messages from the shared response/debug queues and updates core, instance, V4L2 format, state, and buffer completion state.

## Important APIs/data structures
The file exports `iris_hfi_gen1_response_ops_init()`. Internally it uses gen1 response packet structs, `pkt_infos[]` for minimum packet-size validation, `struct iris_inst`, `struct iris_core`, V4L2 m2m queues, `struct iris_buffer`, and state/buffer helpers.

## Control flow
The response handler drains message packets, validates each packet type/size, and dispatches system init/property, event notifications, ETB done, FTB done, flush/release/resource completions, and session end responses. System init completes `core_init_done`; system errors mark core and all instances error and schedule system recovery work. Source-change events parse changed properties, update source/capture formats, crop, colorspace, firmware min counts, and min-buffer controls, flush output when needed, notify V4L2 source change, and set DRC-last state. ETB/FTB handlers find queued buffers, clear queued attributes, set timestamps/payload/frame flags/errors/EOS, and complete vb2 buffers.

## Dependencies
It depends on bitfield helpers, V4L2 m2m, `iris_hfi_gen1.h`, `iris_hfi_gen1_defines.h`, `iris_instance.h`, `iris_vdec.h`, `iris_vpu_buffer.h`, HFI queue APIs, and common color conversion helpers.

## Integration points
IRQ handling invokes this file through `core->hfi_response_ops`. Gen1 command waits are completed here. Buffer code is called to return user buffers, and decoder code is called to emit source-change notifications.

## Risks
Packet casting relies on firmware-provided sizes and the local `pkt_infos[]` table. Missing or incorrect buffer matching by tag/offset can force instance error. Source-change parsing walks variable property blobs manually, so unknown/malformed property lengths can desynchronize parsing. Error handling marks vb2 queues error for fatal session failures.

## Test/build signals
Signals include system init completion, image-version debug handling, ETB/FTB completion for decode and encode, source-change event delivery, min-buffer control updates, flush completion, release-buffer completion, debug queue logging, and fatal system/session error propagation.
