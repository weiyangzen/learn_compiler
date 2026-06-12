# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/pio.c

## Purpose
This file implements the PIO transport backend for MIPI I3C HCI. It drives command, response, transfer-data, and IBI FIFO ports using interrupt thresholds and software queues.

## Important APIs/Data Structures
`struct hci_pio_data` tracks current and queued command, RX, TX, and response transfers plus threshold state and enabled IRQ bits. `struct hci_pio_ibi_data` tracks the currently assembled IBI segment/slot. `struct hci_pio_dev_ibi_data` stores per-device IBI pool and maximum payload length. The exported `mipi_i3c_hci_pio` operation table implements `hci_io_ops`.

## Control Flow
Initialization reads FIFO sizes, programs data and queue thresholds, disables IRQ signaling, and enables error status. Queueing links `hci_xfer` objects into command/data/response chains, opportunistically services FIFOs, writes command descriptors, and enables needed IRQs. IRQ handling processes IBI, RX, TX, response, warning, error, and command-ready conditions, then rewrites the signal-enable mask. Response handling validates TIDs, collects trailing RX bytes, handles short/over-read movement between queued RX transfers, stores responses, and completes waiters.

## Dependencies
The backend depends on Linux MMIO and I3C generic IBI pools plus `hci.h`, `cmd.h`, and `ibi.h`.

## Integration Points
`core.c` selects PIO when DMA is unavailable or a quirk disables RHS/DMA. `cmd_v1.c` supplies two-word descriptors and `cmd_v2.c` supplies four-word descriptors. `core.c` calls `mipi_i3c_hci_pio_reset()` on PIO errors.

## Risks
The backend has complex queue ownership across command, data, and response lists, making timeout/dequeue correctness important. Error handling resets PIO hardware and completes pending responses with terminated status. Partial-word RX/TX handling is endian-sensitive. IBI assembly must drain payloads even when no slot is available.

## Test/Build Signals
Build coverage validates PIO register and queue code. Runtime signals include correct FIFO threshold logs, command/response TID matches, transfers that cover immediate, regular, partial-word, and short-read cases, IBI delivery, and clean cleanup with no active transfer BUG conditions.
