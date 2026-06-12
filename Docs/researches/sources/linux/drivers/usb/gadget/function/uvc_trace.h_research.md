# Research: sources/linux/drivers/usb/gadget/function/uvc_trace.h

## Purpose
This header declares tracepoints for observing UVC gadget USB request flow. It captures request pointer, transfer length, and current queued-request count for queue and completion events.

## Important APIs and Data Structures
The trace event class is `uvcg_video_req`, with fields for `struct usb_request *req`, `u32 length`, and `u32 queued`. It defines two events: `uvcg_video_complete` and `uvcg_video_queue`.

## Control Flow
Callers invoke generated helpers such as `trace_uvcg_video_queue(req, queued)` and `trace_uvcg_video_complete(req, queued)`. The trace event class copies `req->length` and the supplied queued count into the trace record, then formats them for trace output.

## Dependencies
The header depends on Linux tracepoint APIs, USB gadget request definitions, basic integer types, and the generated trace include mechanism. `TRACE_INCLUDE_FILE` is set to `uvc_trace`, and `TRACE_INCLUDE_PATH` is set to the current directory.

## Integration Points
`uvc_trace.c` instantiates the declarations. `uvc_video.c` uses the generated trace helpers around endpoint queueing and completion to correlate request size with queue depth.

## Risks
The tracepoint captures `req->length`, not actual completion length or status, so consumers must combine it with other debugging for full transfer diagnosis. The include guard must allow `TRACE_HEADER_MULTI_READ` for trace generation; changing it can break tracepoint builds.

## Test and Build Signals
Build signals include successful tracepoint code generation. Runtime signals include events under `uvcg:uvcg_video_queue` and `uvcg:uvcg_video_complete` with plausible queued counts during UVC streaming.
