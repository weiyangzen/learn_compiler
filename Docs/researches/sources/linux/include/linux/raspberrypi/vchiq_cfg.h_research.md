# Research: sources/linux/include/linux/raspberrypi/vchiq_cfg.h

## Purpose
This header defines VCHIQ protocol configuration constants, compatibility versions, resource limits, and default debug/statistics settings.

## Important APIs/data structures
`VCHIQ_MAGIC` identifies the shared-memory protocol. `VCHIQ_VERSION`, `VCHIQ_VERSION_MIN`, and feature-introduction version constants describe compatibility. Resource constants define maximum states, services, slots, slots per side, current bulks, and service bulks. `VCHIQ_ENABLE_DEBUG` and `VCHIQ_ENABLE_STATS` default to enabled unless overridden.

## Control flow
Core initialization compares magic and version fields in shared state using these constants. Queue and array sizes in core structures derive from the resource limits. Conditional debug/statistics code compiles based on the debug/stats macros.

## Dependencies
`VCHIQ_MAGIC` depends on `VCHIQ_MAKE_FOURCC()` from `vchiq.h`, so consumers normally include this through `vchiq_core.h` after public VCHIQ definitions.

## Integration points
`vchiq_core.h` uses these values to size shared slot arrays, service tables, bulk queues, and version negotiation. User and kernel clients rely on version constants for feature availability such as close-delivered and synchronous mode.

## Risks
Changing limits changes structure sizes and shared-memory layout. Version constants are compatibility ABI; increasing `VCHIQ_VERSION_MIN` can reject older peers, while failing to update it for incompatible changes can permit unsafe communication.

## Test/build signals
Signals include successful VCHIQ core builds, shared-memory slot-zero validation, peer version negotiation, services near the configured maximum, bulk queue saturation tests, and debug/statistics compilation with overrides.
