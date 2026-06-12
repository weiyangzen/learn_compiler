# Research: sources/linux/drivers/staging/greybus/audio_gb.c

## Purpose
`audio_gb.c` implements synchronous helper wrappers for the generic Greybus Audio Device Class protocol. It retrieves topology, gets/sets controls, enables/disables widgets, configures PCM parameters, and activates/deactivates TX/RX streams.

## Important APIs/data structures
- Exports `gb_audio_gb_get_topology()`, `gb_audio_gb_get_control()`, `gb_audio_gb_set_control()`, `gb_audio_gb_enable_widget()`, `gb_audio_gb_disable_widget()`, PCM get/set helpers, TX data-size/activate/deactivate helpers, and RX data-size/activate/deactivate helpers.
- Uses Greybus protocol request/response structs such as `gb_audio_get_topology_size_response`, `gb_audio_topology`, `gb_audio_ctl_elem_value`, and PCM/data-size request types.

## Control flow
Each function builds a request struct, converts scalar fields to little endian, calls `gb_operation_sync()`, and converts response fields back. Topology retrieval first asks for topology size, validates the size against `sizeof(*topo)`, allocates a buffer, and requests the full topology payload.

## Dependencies
Depends on Greybus operation APIs, Greybus audio protocol type constants, memory allocation, endian helpers, and `audio_codec.h` declarations.

## Integration points
`audio_module.c` uses topology retrieval during bundle probe. `audio_topology.c` generated controls call get/set control helpers. DAPM events use enable/disable widget helpers. `audio_codec.c` uses PCM and TX/RX activation helpers during dynamic module stream setup.

## Risks
Topology allocation ownership is passed to callers and must be freed correctly. Response payload sizes beyond initial topology-size validation are trusted. The helpers are synchronous, so callers must handle runtime PM and locking around potentially blocking Greybus operations.

## Test/build signals
Build signals are exported symbols consumed by audio codec/module/topology code. Runtime signals include successful topology fetch, ALSA control get/put working through Greybus, and stream activation/deactivation operations completing without ratelimited errors.
