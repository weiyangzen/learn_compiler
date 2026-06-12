# Research: sources/linux/include/acpi/pcc.h

## Purpose
Declares the Linux Platform Communications Channel mailbox wrapper used by ACPI features that communicate with platform firmware through PCCT-defined shared memory.

## Important APIs/Data Structures
Important items are `struct pcc_mbox_chan`, PCC shared-memory signature and command/status bit macros, `MAX_PCC_SUBSPACES`, `pcc_mbox_request_channel()`, and `pcc_mbox_free_channel()`.

## Control Flow
With `CONFIG_PCC`, clients request a mailbox channel for a PCCT subspace and later free it. Without PCC support, the request helper returns `ERR_PTR(-ENODEV)` and free is a no-op.

## Dependencies
Includes Linux mailbox controller and client headers. ACPI PCCT table structures live in `actbl2.h`.

## Integration Points
Used by CPPC, RAS, and other ACPI/platform mechanisms that use PCC doorbells, shared-memory command/status fields, and mailbox notifications.

## Risks
Subspace IDs must be validated against PCCT data and `MAX_PCC_SUBSPACES`. Shared-memory command completion and error bits require careful ordering and timeout handling in implementation code.

## Test/Build Signals
Build with `CONFIG_PCC` checks real mailbox declarations; disabled builds check the stub contract. Runtime signal is successful PCC channel allocation and command completion through firmware.
