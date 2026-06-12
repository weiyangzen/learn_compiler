# Research: sources/linux/sound/usb/line6/variax.c

## Purpose
`variax.c` supports Line 6 Variax Workbench and the Variax interface of PODxt Live devices. It is a control/MIDI-oriented driver that performs a staged startup handshake, sends an activation SysEx, registers the ALSA card after device initialization, and binds the relevant USB interfaces to the common Line 6 core.

## Important APIs/Data Structures
- `struct usb_line6_variax` embeds `struct usb_line6`, keeps the activation-message buffer, and tracks startup progress.
- Startup states are `VARIAX_STARTUP_VERSIONREQ`, `VARIAX_STARTUP_ACTIVATE`, and `VARIAX_STARTUP_SETUP`.
- `variax_init_version`, `variax_init_done`, and `variax_activate` are fixed SysEx byte sequences used during initialization.
- `variax_activate_async()` modifies the activation byte and sends the raw message asynchronously.
- `line6_variax_process_message()` detects reset, version, and initialization-done messages.
- `variax_properties_table` defines control endpoints and capabilities for PODxt Live Variax and standalone Variax Workbench.

## Control Flow
Probe delegates to `line6_probe()` with `variax_init()`. Initialization installs message, disconnect, and startup callbacks, duplicates the activation buffer, and schedules the first startup delay.

The startup function repeatedly schedules itself and sends version requests while waiting for a version response. When the message processor sees the initialization version sequence, it advances to activation, cancels the pending retry, and schedules activation after a short delay. Activation sends the modified SysEx, advances to setup, and schedules final setup. When the device sends the initialization-done sequence, the code schedules setup immediately if not already there. Setup registers the ALSA card.

## Dependencies
- Line 6 core raw async messaging, version request, probe, disconnect, and PM callbacks.
- USB matching and module registration APIs.
- ALSA card registration through the common Line 6 card object.
- Kernel delayed work for startup sequencing.

## Integration Points
The driver exposes Variax control/MIDI devices through the shared Line 6 core rather than defining PCM properties. For PODxt Live, it binds interface 1 separately from the POD audio/control interface handled by `pod.c`. The property table declares control MIDI capability and endpoint addresses used by common Line 6 transfer code.

## Risks
- Startup depends on exact SysEx byte comparisons at fixed offsets; firmware variants could break recognition.
- Version requests are retried by delayed work until a response arrives, so cancellation and progress transitions must avoid duplicate registration.
- The activation buffer is heap-owned and must be freed in disconnect.
- `snd_card_register()` in setup is not checked for errors in this file.

## Test/Build Signals
Build signals include module registration as `Variax Workbench USB driver`. Runtime signals include successful card registration after the activation handshake, expected `VARIAX reset` informational logs on reset, stable control/MIDI communication, and clean disconnect without activation-buffer leaks.
