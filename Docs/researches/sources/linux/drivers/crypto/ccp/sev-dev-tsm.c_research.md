# Research: sources/linux/drivers/crypto/ccp/sev-dev-tsm.c

## Purpose
Bridges SEV-TIO firmware support with the generic PCI TSM framework. It discovers eligible PF0 devices, manages IDE stream setup/teardown, relays SPDM payloads over DOE, and registers or unregisters the SEV-backed TSM provider.

## Important APIs/Data Structures
- `sev_tsm_init_locked()` and `sev_tsm_uninit()` are the SEV-core hooks for enabling or disabling PCI TSM support.
- `sev_tsm_ops` registers `probe`, `remove`, `connect`, and `disconnect` callbacks with the generic TSM layer.
- `struct tio_dsm` and `struct tsm_dsm_tio` from `sev-dev-tio.h` carry per-device TIO and IDE state.
- Helper families such as `stream_alloc()`, `streams_setup()`, `streams_enable()`, and `streams_unregister()` coordinate PCI IDE stream lifecycle.

## Control Flow
- `sev_tsm_init_locked()` first calls `sev_tio_init_locked()` to ensure firmware-side TIO support is enabled, then registers a `tsm_dev`, snapshots the returned `sev_tio_status`, and logs the negotiated buffer/capability limits.
- `dsm_probe()` only accepts PF0 devices and wraps them in a `pci_tsm_pf0` plus SEV-private state.
- `dsm_connect()` validates that the DOE mailbox supports secure-session transport, allocates at least the default IDE stream, issues `sev_tio_dev_create()`, derives traffic-class and stream IDs, then calls `sev_tio_dev_connect()`. If firmware requests SPDM, `sev_tio_spdm_cmd()` loops through DOE exchanges until completion.
- On disconnect, the file tries normal firmware disconnect first, retries with `force=true` during failure or shutdown-sensitive cases, then reclaims TIO resources and tears down IDE streams.

## Dependencies
- Depends on SEV-TIO transport functions from `sev-dev-tio.c`.
- Uses PCI IDE, PCI DOE, PCIe topology helpers, and the generic `tsm_register()` / `tsm_unregister()` framework.
- Reads hardware topology values like root-port port number and segment ID from PCI config space.

## Integration Points
- Called from SEV core after SNP/TIO initialization; stores `tsmdev` and `tio_status` inside `struct sev_device`.
- Presents SEV-backed TSM functionality to the rest of the PCI subsystem rather than to userspace directly.
- The SPDM loop hands off request/response payloads between firmware-owned TIO buffers and DOE mailbox transport.

## Risks
- Connection teardown has many moving parts: firmware device context, SPDM continuation state, IDE stream state, and DOE mailbox expectations. Partial failure handling is complex.
- The code forces some IDE configuration values on root ports and endpoints, which is powerful but easy to regress if PCI IDE semantics evolve.
- Runtime assumptions around PF0-only handling and mailbox feature matching are strict and can reject otherwise present hardware paths.

## Test/Build Signals
- `MODULE_IMPORT_NS("PCI_IDE")` signals a hard build/runtime dependency on the PCI IDE namespace.
- Runtime notices about TIO status and PCI debug/warn messages around stream setup are key observability points.
- Effective testing requires hardware or emulation with SEV-TIO, DOE, PCI IDE, and TSM enabled together.
