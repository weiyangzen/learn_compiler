# Research: sources/linux/sound/soc/sof/sof-client-ipc-msg-injector.c

## Purpose
Implements a debugfs auxiliary client for sending arbitrary IPC messages to SOF firmware and reading replies, with separate IPC3 and IPC4 buffer handling.

## Important APIs/Data Structures
Defines `struct sof_msg_inject_priv`, debugfs file `ipc_msg_inject`, IPC type tracking, max payload size, TX/RX buffers, and auxiliary driver `snd_sof.msg_injector`.

## Control Flow
Probe sizes buffers from the client IPC max payload and chooses IPC4 or generic file ops. Generic write copies a full IPC message and sends it; read returns the IPC reply header-sized payload. IPC4 write copies the u64 header plus payload into `struct sof_ipc4_msg`, initializes RX storage, sends the message, and read returns header plus large-config payload when applicable.

## Dependencies
Depends on SOF client APIs, debugfs, auxiliary bus, runtime PM, SOF IPC3/IPC4 headers, and user-copy helpers.

## Integration Points
Exposes firmware IPC testing under SOF debugfs. Uses `sof_client_ipc_tx_message()` and `sof_client_boot_dsp()` to integrate with normal PM and boot flow.

## Risks
Malformed messages can crash firmware or trigger unexpected control paths. IPC4 payload bounds compare data size to max payload, while allocation includes message metadata; tests should include boundary sizes. Concurrent access can overwrite shared TX/RX buffers.

## Test/Build Signals
Runtime validation includes debugfs read/write for IPC3 and IPC4 devices, large-config get reply reads, PM autosuspend behavior, and error returns on firmware IPC failure.
