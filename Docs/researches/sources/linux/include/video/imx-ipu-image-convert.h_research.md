# Research: sources/linux/include/video/imx-ipu-image-convert.h

## Purpose
`imx-ipu-image-convert.h` declares the asynchronous i.MX IPU image conversion API. It lets V4L2 or related drivers validate/adjust image formats, prepare reusable conversion contexts, queue DMA-backed conversion runs, abort work, and request a one-shot conversion.

## Important APIs/Data Structures
`struct ipu_image_convert_ctx` is opaque. `struct ipu_image_convert_run` is the caller-visible run object with context pointer, input/output DMA addresses, completion status, and private list linkage. `ipu_image_convert_cb_t` is the completion callback type. The exported operations are `ipu_image_convert_adjust()`, `ipu_image_convert_verify()`, `ipu_image_convert_prepare()`, `ipu_image_convert_unprepare()`, `ipu_image_convert_queue()`, `ipu_image_convert_abort()`, and `ipu_image_convert()`.

## Control Flow
Format negotiation should call `ipu_image_convert_adjust()` from try-format style paths and `ipu_image_convert_verify()` before committing a stream. Streaming setup calls `ipu_image_convert_prepare()` with an IPU handle, IC task, input/output `struct ipu_image`, rotation mode, and callback. For each buffer pair, the caller dynamically allocates a `struct ipu_image_convert_run`, fills `ctx`, `in_phys`, and `out_phys`, then calls `ipu_image_convert_queue()`. Completion returns the same run through the callback with `status` set. Shutdown or cancellation calls `ipu_image_convert_abort()` and/or `ipu_image_convert_unprepare()`. `ipu_image_convert()` combines prepare and initial queue for one-shot use.

## Dependencies
The header includes `<video/imx-ipu-v3.h>`, which supplies `struct ipu_soc`, `struct ipu_image`, `enum ipu_ic_task`, and `enum ipu_rotate_mode`. The run object uses `dma_addr_t` and `struct list_head` through that include context.

## Integration Points
The intended integration is V4L2 stream negotiation and mem2mem device execution. It connects IPU IC task selection, DMA buffer addresses, and rotation handling to callback-driven completion. It also integrates with the lower-level IPU v3 API declared in `imx-ipu-v3.h`.

## Risks
Run objects must be dynamically allocated and retained until callback completion; stack allocation creates use-after-return risk. The input/output formats must already meet IPU restrictions before prepare or one-shot conversion. Abort/unprepare can complete pending runs with error status, so callers must handle callbacks during teardown. The comments contain a repeated spelling typo in "restrictions", but the behavioral contract is clear.

## Test/Build Signals
Build signals include C files compiling against the callback, opaque context, and queue/unprepare signatures. Functional signals are successful format adjustment/verification, callback completion for queued runs, correct error callbacks for abort/unprepare, and no leaked run objects after streaming stop.
