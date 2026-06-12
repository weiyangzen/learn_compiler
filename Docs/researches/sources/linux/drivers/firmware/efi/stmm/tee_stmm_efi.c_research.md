# Research: sources/linux/drivers/firmware/efi/stmm/tee_stmm_efi.c

## Purpose
Implements EFI variable services by routing efivar operations to StandaloneMM running behind an OP-TEE pseudo trusted application. On probe it replaces the generic EFI variable backend with TEE-backed operations.

## Important APIs/data structures
`tee_stmm_efi_private` holds the TEE context, session, and device. Global `max_payload_size` and `max_buffer_size` gate allocations. `tee_efivar_ops` provides `get_variable`, `get_next_variable`, `set_variable`, `query_variable_store`, and `query_variable_info`.

## Control flow
Probe opens an OP-TEE context, opens the STMM PTA session, asks firmware for maximum payload size, unregisters generic efivar ops, and registers TEE ops. Each variable operation allocates a communication buffer with `setup_mm_hdr()`, fills the function-specific payload, calls `mm_communicate()`, then copies results back and frees pages.

## Dependencies
Uses Linux TEE client APIs, EFI variable APIs, UCS-2 helpers, page allocation, and the protocol layouts from `mm_communication.h`.

## Integration points
Registers as a `tee_client_driver` matched by `PTA_STMM_UUID`. Integrates with `efivars_register()` and restores generic efivars on remove.

## Risks
The driver relies on shared global state and only one active efivar backend. Payload trimming and read-only property checks are safety-critical. Firmware bugs are partly worked around by subtracting two bytes from max payload.

## Test/build signals
Built when the TEE STMM EFI driver is enabled. Runtime signals include the log line using TEE-based EFI runtime variable services and successful efivar enumeration, reads, writes, and query-info calls.
