# Research: sources/linux/sound/soc/sof/sof-client-ipc-kernel-injector.c

## Purpose
Implements a debugfs auxiliary client that injects a user-provided IPC message into the SOF kernel receive path rather than sending it to firmware.

## Important APIs/Data Structures
Defines `struct sof_msg_inject_priv`, debugfs file `kernel_ipc_msg_inject`, a max-size kernel buffer, and auxiliary driver `snd_sof.kernel_injector`.

## Control Flow
Write copies user data into the kernel buffer, resumes runtime PM, boots DSP if needed, then calls `sof_client_ipc_rx_message()` with the buffer interpreted as a SOF IPC header. Probe allocates the buffer sized to the IPC max payload and enables autosuspend runtime PM.

## Dependencies
Depends on SOF client API, debugfs, auxiliary bus, runtime PM, and SOF IPC header definitions.

## Integration Points
Useful for testing kernel-side IPC receive handlers without firmware generating the message. It lives under the SOF client debugfs root.

## Risks
This is a powerful debug/test interface: malformed injected messages can exercise unexpected kernel IPC paths. It does not reject crashed firmware on open unlike the message injector. The write path ignores the return value from `sof_client_ipc_rx_message()`.

## Test/Build Signals
Builds as a SOF client module importing `SND_SOC_SOF_CLIENT`. Runtime validation includes debugfs creation, bounded writes, PM balance, and expected kernel-side IPC handler behavior.
