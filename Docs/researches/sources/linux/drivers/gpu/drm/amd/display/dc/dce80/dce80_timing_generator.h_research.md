# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.h

## Purpose
This header exposes the DCE8 timing generator constructor and documents that the DCE8 implementation inherits from DCE11.0.

## Important APIs/Data Structures
The sole declared API is `dce80_timing_generator_construct(struct dce110_timing_generator *tg, struct dc_context *ctx, uint32_t instance, const struct dce110_timing_generator_offsets *offsets)`. It accepts the inherited DCE110 object, display core context, instance number, and caller-supplied base offsets.

## Control Flow
The header has no executable control flow. It provides include guards, includes `timing_generator.h` and graphics object identifiers, then exposes construction to resource factory code.

## Dependencies
It depends on declarations for `struct dce110_timing_generator`, `struct dc_context`, and timing generator infrastructure. Those are provided indirectly by the timing generator include and surrounding AMD display headers.

## Integration Points
Generation-specific resource code includes this header to instantiate DCE8 timing generators while using the generic timing generator base interface at runtime.

## Risks
The constructor signature exposes DCE110 internals by design. Mismatched offsets, instance IDs, or missing DCE110 declarations will break either compilation or hardware register addressing.

## Test/Build Signals
Header build signals are clean compilation of users that call the constructor. Runtime validation belongs to the `.c` implementation: mode set, CRTC enable/disable, scanout position, blanking, CRC, and reset-trigger paths.
