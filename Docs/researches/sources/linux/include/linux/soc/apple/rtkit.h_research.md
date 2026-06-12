# Research: sources/linux/include/linux/soc/apple/rtkit.h

## Purpose
Defines the Apple RTKit IPC client API used by drivers that communicate with Apple SoC coprocessors running RTKit firmware.

## Important APIs/Data Structures
`struct apple_rtkit_shmem` describes shared buffers, IOVA, size, mapping ownership, and private data. `struct apple_rtkit_ops` supplies crash, message receive, early atomic receive, and shared-memory setup/destroy callbacks. Public APIs initialize/free/reinit an RTKit instance, boot/quiesce/wake/shutdown/poweroff/idle it, test running/crashed state, start endpoints, send messages, and poll incoming messages.

## Control Flow
A client initializes RTKit during probe, starts the coprocessor externally, boots RTKit, starts required endpoints, sends endpoint messages, and receives replies through early or worker-context callbacks. Power-management paths call quiesce, wake, shutdown, idle, or poweroff.

## Dependencies
Depends on device, mailbox client, completion, DMA address, type, and MMIO annotation support.

## Integration Points
Apple coprocessor drivers use this as their firmware transport. Shared-memory callbacks integrate RTKit buffers with DMA/IOMMU or firmware-owned memory.

## Risks
`recv_message_early` runs in atomic context and must not sleep. Shared-memory ownership must be honored. `apple_rtkit_poweroff()` can be unrecoverable without full SoC reset on some coprocessors.

## Test/Build Signals
Build signals are Apple SoC clients linking against RTKit. Runtime signals include boot handshake completion, endpoint startup, message completions, crash callbacks, and suspend/resume quiesce/wake behavior.
