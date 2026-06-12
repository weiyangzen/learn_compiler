# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_auxless.h

## Purpose
Declares the AUX-less DP link-training entry point.

## Important APIs/Data Structures
- `dp_perform_link_training_skip_aux()` accepts a `dc_link`, link resources, and target link settings, then returns a boolean success indication.

## Control Flow
The header contains no executable logic. It exposes the simplified training path to the surrounding DP link code.

## Dependencies
- Includes `link_dp_training.h` for shared DP training types.

## Integration Points
- Provides the declaration consumed by code that selects an AUX-less training mode.
- Keeps the auxless implementation isolated from the normal CR/EQ API declarations.

## Risks
- The boolean return type cannot describe detailed `enum link_training_result` failure modes.
- Since the implementation always logs success when it completes, callers need separate policy to decide when this path is legitimate.

## Test/Build Signals
- Build-time validation is limited to matching the implementation signature.
- Hardware validation is required for any platform using this mode.
