# Research: sources/linux/sound/soc/sof/amd/acp-ipc.c

## Purpose
Implements ACP-specific SOF IPC mailbox access, host-to-DSP interrupt triggering, reply handling, stream position reads, and mailbox/window offsets.

## Important APIs/Data Structures
Exports `acp_mailbox_write()`, `acp_mailbox_read()`, `acp_sof_ipc_send_msg()`, `acp_sof_ipc_irq_thread()`, `acp_sof_ipc_msg_data()`, `acp_set_stream_data_offset()`, and mailbox offset helpers. Uses `struct snd_sof_ipc_msg`, `struct scratch_ipc_conf`, and `struct acp_dsp_stream`.

## Control Flow
Send path acquires the ACP hardware semaphore, writes the host mailbox, marks host message state, triggers DSP software interrupt, and releases the semaphore. IRQ thread handles boot messages, DSP requests, DSP replies, panic detection, and probe stream position interrupts.

## Dependencies
Depends on ACP scratch copy helpers, `snd_sof_ipc_msgs_rx()`, `snd_sof_ipc_reply()`, SOF panic handling, compressed stream notification, and ACP descriptor register offsets.

## Integration Points
Installed into `sof_acp_common_ops` as `.send_msg`, `.ipc_msg_data`, `.set_stream_data_offset`, `.get_mailbox_offset`, and `.irq_thread`.

## Risks
Semaphore timeout returns `-EINVAL`; stuck firmware can block IPC. Reply size validation excludes probe replies, so protocol changes must preserve that special case.

## Test/Build Signals
Runtime evidence includes successful FW_READY processing, IPC replies, stream pointers, and panic dumps on bad firmware state.
