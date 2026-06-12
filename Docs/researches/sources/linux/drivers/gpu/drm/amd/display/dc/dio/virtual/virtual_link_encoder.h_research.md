# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/virtual/virtual_link_encoder.h

## Purpose
This header declares the constructor for the virtual link encoder.

## Important APIs/data structures
- `virtual_link_encoder_construct(struct link_encoder *enc, const struct encoder_init_data *init_data)` initializes a caller-provided generic link encoder as a virtual encoder.
- The header includes `link_encoder.h`, making the generic link encoder and initialization data contracts visible.

## Control flow
There is no executable control flow in this header. It only exposes the constructor implemented by `virtual_link_encoder.c`.

## Dependencies
The sole dependency is the generic link encoder interface. The implementation behind this declaration also depends on DM services for memory freeing, but this header keeps that detail private.

## Integration points
Resource construction code can include this header to construct virtual link encoders using the same `struct link_encoder` interface used by physical encoders.

## Risks
The header does not declare allocation ownership; callers need to know whether the `struct link_encoder` storage is embedded or heap allocated and whether the virtual `.destroy` callback will free it.

## Test/build signals
Successful compilation of virtual display resource creation is the main signal. Runtime validation should confirm constructor use results in `SIGNAL_TYPE_VIRTUAL` and `ENGINE_ID_VIRTUAL` behavior through the common link encoder API.
