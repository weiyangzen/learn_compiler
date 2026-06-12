# Research: sources/linux/drivers/soc/ti/knav_qmss_acc.c

## Purpose
Implements accumulator-backed queue notification support for Keystone QMSS ranges. It configures PDSP accumulator channels, allocates DMA-visible list buffers, handles accumulator interrupts, and feeds accumulated descriptors into queue instances.

## Important APIs/Data Structures
The exported entry point is `knav_init_acc_range`. Internal operations are provided through `knav_acc_range_ops`, with `init_range`, `free_range`, `init_queue`, `open_queue`, `close_queue`, and `set_notify` hooks. It uses `struct knav_acc_info`, `struct knav_acc_channel`, `struct knav_reg_acc_command`, and `struct knav_queue_inst` from `knav_qmss.h`.

## Control Flow
Range initialization parses the five-cell `accumulator` property, validates channel and pacing settings, finds a started PDSP, handles optional `multi-queue`, allocates two DMA list buffers per channel, and installs accumulator range ops. Range start sends enable commands to the PDSP. Interrupt handling syncs the active list for CPU, walks descriptor entries, maps entries to queue instances, appends descriptors to per-queue software rings, notifies registered queue handles, clears and returns the list to the device, flips buffers, resets interrupt counts, and acknowledges EOI.

## Dependencies
Depends on DMA mapping/sync APIs, IRQ request/free/affinity, OF properties, PDSP command and INTD registers, and queue notification support from `knav_qmss_queue.c`.

## Integration Points
`knav_qmss_queue.c` calls `knav_init_acc_range` for queue ranges with an `accumulator` property and uses the installed `knav_range_ops` when queues are opened, closed, or notification state changes. Client queue handles receive callbacks through `knav_queue_notify`.

## Risks
Accumulator list parsing is sensitive to `ACC_LIST_ENTRY_WORDS`, queue-base alignment, and multi-queue masks. Descriptor overflow drops entries when the software ring reaches `ACC_DESCS_MAX`. IRQ affinity setup failures can leave requested IRQs with unexpected CPU routing, and PDSP command polling has no explicit timeout.

## Test/Build Signals
Build with Keystone QMSS accumulator support and firmware-loaded PDSPs. Runtime signals include successful accumulator range logs, IRQ requests named `hwqueue-acc-*`, queue notifications after descriptors arrive, retrigger behavior when notifications are re-enabled with pending descriptors, and clean DMA unmap/free during range teardown.
