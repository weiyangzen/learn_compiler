# Research: sources/linux/drivers/staging/greybus/audio_module.c

## Purpose
`audio_module.c` is the Greybus Audio class bundle driver. It discovers management/data CPorts, creates Greybus connections, fetches and parses topology, registers the module with the ALSA dummy codec and audio manager, handles incoming audio events, and tears down resources on disconnect.

## Important APIs/data structures
- Uses `struct gbaudio_module_info` to aggregate connection, topology, jack, and ALSA registration state.
- Creates management connections with `gb_connection_create()` and data connections with `gb_connection_create_offloaded(..., GB_CONNECTION_FLAG_CSD)`.
- Handles `GB_AUDIO_TYPE_STREAMING_EVENT`, `GB_AUDIO_TYPE_JACK_EVENT`, and `GB_AUDIO_TYPE_BUTTON_EVENT`.
- Registers a `greybus_driver` named `gb-audio`.

## Control flow
Probe requires at least one management and one data CPort, allocates module state, creates connections based on CPort protocol IDs, enables management, fetches topology, parses it, enables all data connections, registers dynamic ALSA topology through `gbaudio_register_module()`, publishes an audio manager entry, and drops runtime PM autosuspend. Disconnect resumes the bundle, unregisters the codec module, removes the manager entry, releases topology, disables/destroys all connections, and frees module state. Runtime PM suspend/resume disables and re-enables management/data connections.

## Dependencies
Depends on Greybus bundle/connection/runtime PM APIs, ALSA jack reporting through codec structures, topology parser, audio manager, and generic Greybus audio protocol helpers.

## Integration points
This driver binds bundles with `GREYBUS_CLASS_AUDIO`. It supplies module data to `audio_codec.c`, topology data to `audio_topology.c`, and user-visible module descriptors to `audio_manager.c`. Incoming Greybus management requests are converted to ALSA jack/button reports.

## Risks
All data connections are assigned `dai->id = 0`, so multiple data CPorts are not distinguished at this layer. If manager add fails, `manager_id` may be negative but probe still succeeds. Runtime PM resume can leave earlier data connections enabled if a later enable fails. Event handlers trust module jack structures to have been initialized by topology/codec registration.

## Test/build signals
Runtime signals include a Greybus audio bundle binding, topology fetch/parse logs, enabled management/data connections, dynamic ALSA controls/widgets/routes, jack/button event reports, and manager module uevents. Build signals are `gb-audio-module.o` linking with topology and codec exports.
