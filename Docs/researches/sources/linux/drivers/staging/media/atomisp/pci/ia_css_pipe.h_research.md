# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_pipe.h

## Purpose
This private pipe header defines the internal `struct ia_css_pipe` object and mode-specific binary/frame settings used behind the public pipe API.

## Important APIs/Data Structures
Important structures include `ia_css_preview_settings`, `ia_css_capture_settings`, `ia_css_video_settings`, `ia_css_yuvpp_settings`, and the central `struct ia_css_pipe`. The exported private functions are `ia_css_pipe_map_queue()` and `sh_css_param_update_isp_params()`.

## Control Flow
The struct ties a public pipe config to selected binaries, frame buffers, pipeline state, output info, continuous RAW buffers, metadata buffers, scaler LUTs, OSYS object, and a unique `pipe_num`. Parameter updates flow through `sh_css_param_update_isp_params()` using current and target pipe handles.

## Dependencies
It includes `ia_css_stream.h`, `ia_css_frame.h`, `ia_css_pipeline.h`, `ia_css_binary.h`, and `sh_css_legacy.h`.

## Integration Points
Public `ia_css_pipe_create/destroy/get_info` APIs allocate and populate this internal object. Stream creation attaches pipes to streams, queue mapping binds buffers to pipe-owned queues, and parameter update paths use the stored pipeline.

## Risks
This is a dense ownership object; incorrect cleanup of mode-specific union fields can leak frames or binaries. `pipe_num` doubles as SP thread/pipeline identity, so token reuse or failure to reset mapping can misroute firmware events.

## Test/Build Signals
Build validates all private type dependencies. Runtime signals include successful pipe creation for preview/video/capture/YUVPP, correct buffer queue routing, and clean stream teardown.
