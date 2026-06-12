# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.c

## Purpose
Provides a minimal no-op HWSS backend for virtual display links. It satisfies the `struct link_hwss` contract without programming physical stream or link hardware.

## Important APIs/Data Structures
- Exports `virtual_setup_stream_encoder`, `virtual_setup_stream_attribute`, `virtual_reset_stream_encoder`, and `get_virtual_link_hwss`.
- Defines static `virtual_link_hwss` with no-op setup/reset/attribute and disable-link hooks.

## Control Flow
- All public setup/reset functions discard their `pipe_ctx`.
- The static disable hook discards link, resource, and signal arguments.
- The getter returns the static vtable.

## Dependencies
- Includes `link_hwss_virtual.h`.
- Depends only on the common HWSS type definitions supplied through the header.

## Integration Points
- Used for virtual signals and by FRL HWSS as no-op stream setup/reset behavior.
- Lets higher-level DPMS/HWSS code operate through the same vtable shape for non-physical outputs.

## Risks
- No-op behavior is correct only when no physical hardware state is required; accidental selection for real links would leave hardware unprogrammed.
- Lack of tracing or assertions makes mistaken use quiet.

## Test/Build Signals
- Build validates the vtable shape.
- Runtime validation is successful virtual display mode creation without physical link programming.
