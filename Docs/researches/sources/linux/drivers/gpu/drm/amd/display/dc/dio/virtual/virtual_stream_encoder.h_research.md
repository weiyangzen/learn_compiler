# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_stream_encoder.h

## Purpose
This header declares creation and construction APIs for the virtual stream encoder.

## Important APIs/data structures
- `virtual_stream_encoder_create(struct dc_context *ctx, struct dc_bios *bp)` allocates and initializes a virtual stream encoder.
- `virtual_stream_encoder_construct(struct stream_encoder *enc, struct dc_context *ctx, struct dc_bios *bp)` initializes caller-provided storage.
- The header includes `stream_encoder.h`, exposing the generic encoder type used by callers.

## Control flow
There is no executable flow in the header. It separates the heap-allocation API from the embedded/object-initialization API.

## Dependencies
The header depends on the generic stream encoder interface and forward-visible DC context/BIOS types included through that interface.

## Integration points
Virtual display resource creation can either allocate a stream encoder through `virtual_stream_encoder_create()` or initialize one supplied by a resource pool using `virtual_stream_encoder_construct()`.

## Risks
Callers must choose the API that matches their ownership model. Mixing allocated and embedded lifetimes can leak or double-free if paired with the wrong cleanup path.

## Test/build signals
Successful compilation of virtual stream resource creation validates declarations. Runtime signals include correct `ENGINE_ID_VIRTUAL` construction and no physical register activity through the stream encoder API.
