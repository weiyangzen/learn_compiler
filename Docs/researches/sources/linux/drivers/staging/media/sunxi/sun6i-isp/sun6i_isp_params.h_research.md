# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_params.h

## Purpose
This header declares the Sun6i ISP params metadata-output component, including state, video-node container, and public configuration/state/setup functions.

## Important APIs/Data Structures
It defines `SUN6I_ISP_PARAMS_NAME`, `struct sun6i_isp_params_state`, and `struct sun6i_isp_params`. State tracks queued parameter buffers, one pending buffer, whether default configuration has been applied, and whether the params queue is streaming.

## Control Flow
No executable flow exists here. The declared state helpers are called by the core ISP state machine around hardware parameter-load events.

## Dependencies
It depends on V4L2 device types and a forward declaration of `struct sun6i_isp_device`.

## Integration Points
Included by the shared ISP header, core, proc, and params implementation. `sun6i_isp_proc.c` depends on `sun6i_isp_params_configure()` before enabling capture.

## Risks
The queue comment appears attached to `struct list_head queue` while the lock is the actual synchronization object; implementation must maintain correct locking. Because only one pending buffer is tracked, update cadence is tied to hardware load events.

## Test/Build Signals
Build validates declarations against `sun6i_isp_params.c`. Runtime validation comes from parameter queue streaming and completion on PARA_LOAD interrupts.
