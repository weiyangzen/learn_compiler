# Research: sources/linux/drivers/acpi/acpi_pcc.c

## Purpose
This file installs the ACPI Platform Communications Channel (PCC) OperationRegion handler so AML can issue PCC commands through the mailbox-backed PCC transport.

## Important APIs/Data Structures
`struct pcc_data` contains the requested `pcc_mbox_chan`, completion, mailbox client, and copied `acpi_pcc_info` context. `static struct acpi_pcc_info pcc_ctx` is the root handler context. The key routines are `pcc_rx_callback()`, `acpi_pcc_address_space_setup()`, `acpi_pcc_address_space_handler()`, and `acpi_init_pcc()`.

## Control Flow
`acpi_init_pcc()` registers an address-space handler for `ACPI_ADR_SPACE_PLATFORM_COMM`. On first region setup, `acpi_pcc_address_space_setup()` allocates `struct pcc_data`, requests the PCC mailbox channel for the specified subspace, verifies interrupt-driven txdone support, and returns the region context. Each AML access handled by `acpi_pcc_address_space_handler()` copies the caller buffer into PCC shared memory, sends a mailbox message, waits for the completion with a timeout scaled from nominal channel latency, marks txdone, and copies the shared-memory response back into the ACPI value buffer.

## Dependencies
The file depends on ACPI PCC table/context definitions, the mailbox-based PCC transport in `<acpi/pcc.h>`, completions, and I/O-memory copy helpers.

## Integration Points
The integration point is AML PCC OperationRegion access. The mailbox layer supplies the transport abstraction and completion callback.

## Risks
Timeout policy is deliberately heuristic (`PCC_CMD_WAIT_RETRIES_NUM * latency`), so slow remote processors may still be misclassified as failed. The handler assumes interrupt-backed completion; channels without `txdone_irq` are rejected. Shared-memory copy length comes from the context and must match firmware expectations exactly.

## Test/Build Signals
Build is gated by `CONFIG_ACPI_PCC` and `PCC`. Runtime verification requires successful address-space handler installation, mailbox channel lookup, interrupt-backed completion, and round-trip AML PCC commands that return expected response payloads.
