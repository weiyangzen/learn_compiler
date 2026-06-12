# Research: sources/linux/sound/soc/sof/intel/hda-ipc.c

## Purpose
This file implements generic HDA IPC handling for Intel SOF HDA platforms. It covers IPC3 and IPC4 message sending, IRQ thread handling, reply extraction, mailbox/window offsets, stream-position mailbox reads, IPC IRQ detection, and IPC register dumps.

## Important APIs/Data Structures
Exports include `hda_dsp_ipc_send_msg`, `hda_dsp_ipc4_schedule_d0i3_work`, `hda_dsp_ipc4_send_msg`, `hda_dsp_ipc_get_reply`, IPC3 and IPC4 IRQ threads, `hda_dsp_check_ipc_irq`, mailbox/window helpers, `hda_ipc_msg_data`, `hda_set_stream_data_offset`, `hda_ipc4_dsp_dump`, `hda_check_ipc_irq`, `hda_ipc_irq_dump`, `hda_ipc_dump`, `hda_ipc4_dump`, and `hda_ipc4_tx_is_busy`.

## Control Flow
Sending IPC3 writes the host mailbox and sets HIPCI BUSY. Sending IPC4 checks whether the platform TX register is busy; if so it stores a delayed message, otherwise writes optional payload, extension, and primary BUSY. IRQ threads handle DSP acknowledgements, mask/unmask DONE or BUSY interrupts, process replies under the IPC lock, dispatch DSP notifications through `snd_sof_ipc_msgs_rx()`, and acknowledge completion. IPC4 notification handling temporarily points `rx_data` at a stack message structure while dispatching.

## Dependencies
The file depends on HDA register definitions, SOF IPC3 and IPC4 message formats, tracepoints, HDA telemetry dump support, SOF stream structures, and platform chip descriptors for IPC register addresses and masks.

## Integration Points
`hda-common-ops.c`, `apl.c`, and `cnl.c` install these send, IRQ, dump, mailbox, and stream-data helpers in their ops tables. HDA DSP interrupt dispatch calls `hda_check_ipc_irq()` to decide whether the IPC IRQ thread should run.

## Risks
IPC4 delayed transmit stores only one delayed message pointer, so callers must serialize or tolerate replacement. Reply handling before firmware-ready is intentionally ignored except for logs. Stream-position reads depend on `runtime->private_data` being valid; the code checks for a closed stream after deriving the container, so stream lifetime is sensitive. Interrupt mask/ack ordering is central to avoiding lost IPCs.

## Test/Build Signals
Runtime signals include IPC3/IPC4 command completion, D0I3 delayed work scheduling after non-PM IPC4 messages, CLDMA interrupt wakeups being separated from IPC IRQs, valid stream position offsets, and meaningful IPC register dumps on timeout or panic.
