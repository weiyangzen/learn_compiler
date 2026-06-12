# Research: sources/linux/drivers/mailbox/qcom-ipcc.c

## Purpose
`qcom-ipcc.c` implements the Qualcomm IPCC block as both an IRQ domain and, when clients reference it through `mboxes`, a mailbox controller for sending client/signal pairs.

## Important APIs/data structures
`struct qcom_ipcc` stores device, MMIO base, IRQ domain, dynamically sized mailbox channel array, per-channel client/signal info, embedded controller, channel count, and summary IRQ. `struct qcom_ipcc_chan_info` records the client and signal IDs for a mailbox channel. IRQ-domain callbacks are `qcom_ipcc_domain_map()` and `qcom_ipcc_domain_xlate()`. Mailbox callbacks are `qcom_ipcc_mbox_send_data`, `qcom_ipcc_mbox_shutdown`, and `qcom_ipcc_mbox_xlate`.

## Control flow
Probe maps registers, clears firmware's `CLEAR_ON_RECV_RD` mode if set, gets the summary IRQ, creates an IRQ domain, optionally sets up the mailbox controller, requests the summary IRQ, and stores driver data. Mailbox setup scans all available DT nodes with `mboxes`, counts references to this controller, allocates exactly that many channels, and registers a controller with two-cell xlate. The mailbox xlate allocates a free channel for a client/signal pair and rejects duplicates. Sending composes a hardware IRQ number from client and signal and writes it to `SEND_ID`. The summary IRQ loops reading `RECV_ID` until no pending IRQ, maps each hardware IRQ to a Linux IRQ, clears the signal, and dispatches it with `generic_handle_irq()`.

## Dependencies
The driver depends on OF, irqdomain, generic IRQ handling, mailbox controller APIs, MMIO accessors, and Qualcomm IPCC DT bindings.

## Integration points
Consumers can use IPCC as an interrupt controller with three-cell interrupt specifiers or as a mailbox provider with two-cell client/signal pairs. PM resume logs a pending hwirq if one remains.

## Risks
Mailbox channel capacity is based on a one-time global DT scan; late-created clients are not accounted for. `generic_handle_irq()` is called with the mapping result, so missing mappings would be problematic. Manual `mbox_controller_unregister()` on request-IRQ failure coexists with devm registration and must avoid double-unregister assumptions.

## Test/build signals
Signals include IRQ-domain creation, valid three-cell interrupt translation, mailbox client count detection, duplicate mailbox pair rejection, send writes to `SEND_ID`, summary IRQ dispatch, and cleanup removing the IRQ domain.
