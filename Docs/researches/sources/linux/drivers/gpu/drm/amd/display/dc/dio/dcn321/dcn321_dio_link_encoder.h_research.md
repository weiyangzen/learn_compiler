# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn321/dcn321_dio_link_encoder.h

## Purpose
Declares the DCN3.21 link encoder constructor. This header is intentionally small and leaves register/mask definitions to included DCN31/DCN32-era headers used by the implementation.

## Important APIs/Data Structures
- `dcn321_link_encoder_construct()` initializes a `struct dcn20_link_encoder` from encoder init data, feature support, link/AUX/HPD register tables, and shift/mask tables.

## Control Flow
There is no runtime flow in this header. The constructor declared here is called by resource creation code to attach the DCN321 function table and register tables to a link encoder object.

## Dependencies
It depends on the surrounding display core types for encoder init data, feature support, DCN10 register tables, AUX/HPD register tables, and shift/mask structures.

## Integration Points
The header is the public compile-time connection between DCN321 resource code and `dcn321_dio_link_encoder.c`. It allows other DCN code to instantiate the DCN321-specific link encoder without exposing internal helper details.

## Risks
Because only the constructor is declared, any needed helper reuse must come through other headers. If resource code expects DCN321-specific register macros here, it must include the proper base headers separately.

## Test/Build Signals
Build signals are constructor prototype compatibility and successful linkage with the C implementation. Runtime signals are indirect: successful construction, preferred DIG selection, VBIOS capability import, and link encoder callback operation.
