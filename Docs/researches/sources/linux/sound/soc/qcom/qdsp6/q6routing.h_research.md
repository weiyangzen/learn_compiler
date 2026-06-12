# Research: sources/linux/sound/soc/qcom/qdsp6/q6routing.h

## Purpose

`q6routing.h` declares the stream lifecycle API used by Q6 PCM/ASM frontend code to bind an active PCM stream to the DAPM-selected backend route.

## Important APIs/Data Structures

- `q6routing_stream_open(int fedai_id, int perf_mode, int stream_id, int stream_type)` registers and programs a stream route.
- `q6routing_stream_close(int fedai_id, int stream_type)` tears down COPPs associated with a frontend DAI.

## Control Flow

The header itself has no flow. Its declarations are implemented in `q6routing.c`; callers invoke open during PCM startup/open and close during stream teardown.

## Dependencies

The API depends on frontend DAI IDs, ASM stream IDs, ADM performance modes, and stream direction constants defined outside this header.

## Integration Points

This header is the direct integration point between Q6 frontend PCM/ASM code and the Q6ADM routing component.

## Risks

The API does not encode bounds or direction types, so invalid IDs are caught only by the implementation. The `stream_type` argument is part of the signature but the current implementation uses route state rather than direction-specific behavior.

## Test/Build Signals

Compile signals are successful inclusion by Q6 PCM/ASM code and resolution of exported symbols. Runtime signals are successful routed playback/capture after ALSA mixer route selection.
