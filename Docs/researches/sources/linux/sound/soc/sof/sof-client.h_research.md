# Research: sources/linux/sound/soc/sof/sof-client.h

## Purpose
This header exposes the public SOF client API used by auxiliary client drivers outside the SOF core implementation.

## Important APIs/Data Structures
`struct sof_client_dev` embeds `struct auxiliary_device` and a generic `data` pointer for client-private state. Conversion macros map auxiliary devices or generic devices back to `sof_client_dev`. The API set covers IPC transmit, set/get data, IPC4 module/widget lookup, debugfs root access, DMA device access, firmware version and IPC type queries, DSP boot, core module reference management, IPC RX handler registration, firmware state handler registration, and direct IPC RX message handling.

## Control Flow
The header provides declarations plus the `sof_client_ipc_tx_message_no_reply` convenience inline. Concrete behavior is implemented in `sof-client.c`; client drivers call these helpers from probe, debugfs, compressed stream, or PM paths.

## Dependencies
It depends on Linux auxiliary bus, SOF IPC types, SOF firmware state definitions, and forward declarations for SOF core and debugfs objects.

## Integration Points
Auxiliary SOF client modules include this header to interact with the SOF core without reaching directly into `struct snd_sof_dev`. It is also included by SOF core internals for client-device registration.

## Risks
The embedded auxiliary device means lifetime follows auxiliary bus rules; users must not store stale `sof_client_dev` pointers after unregister. IPC helpers rely on the underlying SOF device having a valid IPC instance.

## Test/Build Signals
Compilation with `CONFIG_SND_SOC_SOF_CLIENT` validates exported prototypes. Runtime signal is successful loading of client modules that import namespace `SND_SOC_SOF_CLIENT`.
