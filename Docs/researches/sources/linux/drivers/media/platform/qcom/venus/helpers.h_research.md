# Research: sources/linux/drivers/media/platform/qcom/venus/helpers.h

## Purpose
This header exposes shared Venus helper routines to decoder, encoder, queue, control, and HFI-adjacent code.

## Important APIs/Data Structures
The API surface covers codec/format checks, buffer lookup and ownership updates, vb2 queue callbacks, mem2mem callbacks, buffer requirement queries, raw/compressed frame-size calculation, HFI property setters, DPB/internal buffer management, timestamp metadata restoration, profile/level conversion, instance initialization, and stride programming.

## Control Flow
No substantial control flow is implemented here. It declares routines whose implementations coordinate queue state, HFI commands, DMA buffers, and PM scaling.

## Dependencies
The header includes vb2 V4L2 buffer definitions and forward-declares `struct venus_inst` and `struct venus_core`. Callers need Venus core/HFI definitions for buffer types and instance fields.

## Integration Points
Decoder and encoder source files can include this header to install vb2 ops, process initial buffers, configure HFI session properties, and manage internal firmware buffers without duplicating protocol details.

## Risks
The helper API is broad and crosses layers. Misusing call ordering, especially session init, buffer allocation, start streaming, and stop streaming, can leave HFI state inconsistent. Many functions expect `venus_inst` fields to be preconfigured by frontend code.

## Test/Build Signals
Build signals are prototype matches with `helpers.c` and call sites. Runtime signals include correct V4L2 queue behavior, successful profile/level queries, valid buffer sizes, and clean stream start/stop across decoder and encoder sessions.
