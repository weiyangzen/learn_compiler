# Research: sources/linux/sound/soc/sof/sof-client.c

## Purpose
This file implements SOF auxiliary client device management and exported helper APIs for SOF client drivers. It lets the SOF core register auxiliary clients, route IPC notifications to clients, expose SOF core state, and coordinate client suspend/resume callbacks.

## Important APIs/Data Structures
Internal list entries are `struct sof_client_dev_entry`, `struct sof_ipc_event_entry`, and `struct sof_state_event_entry`. Public exports include `sof_client_dev_register`, `sof_client_dev_unregister`, `sof_client_ipc_tx_message`, `sof_client_ipc_set_get_data`, IPC4 lookup helpers, debugfs/DMA/fw-version accessors, core module reference helpers, IPC RX handler registration, firmware state handler registration, and client PM helpers.

## Control Flow
`sof_register_clients` registers optional debug clients and asks platform ops to register platform-specific clients. `sof_client_dev_register` allocates a wrapper, duplicates platform data, initializes and adds an auxiliary device, then tracks it in `sdev->ipc_client_list`. Unregister deletes the matching auxiliary device and releases memory through the auxdev release callback. IPC helper functions select IPC3 or IPC4 message sizing before delegating to core IPC functions. Dispatchers identify incoming IPC message type, walk registered handler lists, and invoke matching callbacks.

## Dependencies
It depends on Linux auxiliary bus, SOF core private structures, IPC3/IPC4 headers, mutex/list APIs, module reference APIs, and optional debug-client Kconfig symbols.

## Integration Points
Client drivers such as probes and debug injectors bind through auxiliary device names. The file bridges client modules to SOF core IPC, firmware state, debugfs root, DMA device, and runtime PM suspend/resume flows.

## Risks
Handler unregister and firmware-state dispatch use `ipc_client_mutex`, while registration and IPC dispatch use `client_event_handler_mutex`; that lock split is important to review for races. IPC receive handling is only implemented for IPC3 through `sof_client_ipc_rx_message`.

## Test/Build Signals
Builds should cover combinations of debug client Kconfig options and IPC3/IPC4. Runtime checks include auxiliary device add/delete, client module unload while streams are open, IPC notification callback delivery, and suspend/resume callback ordering.
