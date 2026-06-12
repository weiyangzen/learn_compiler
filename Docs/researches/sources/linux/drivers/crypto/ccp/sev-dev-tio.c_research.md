# Research: sources/linux/drivers/crypto/ccp/sev-dev-tio.c

## Purpose
Implements the low-level SEV-TIO command plumbing used to connect PCI TSM/TDISP flows to SEV firmware. It manages Scatter List Address (SLA) buffers, SPDM request/response bounce state, firmware-owned page transitions, and the concrete SEV command payloads for TIO status/init/device lifecycle commands.

## Important APIs/Data Structures
- `struct sla_addr_t` and the internal `struct sla_buffer_hdr` model firmware-visible buffer addressing and metadata.
- `sev_tio_init_locked()`, `sev_tio_dev_create()`, `sev_tio_dev_connect()`, `sev_tio_dev_disconnect()`, `sev_tio_dev_reclaim()`, and `sev_tio_continue()` are the operational entrypoints.
- Internal helpers such as `sla_alloc()`, `sla_free()`, `sla_expand()`, `sla_buffer_map()`, and `spdm_ctrl_alloc()` manage firmware and host ownership of buffer memory.
- `sev_tio_do_cmd()` is the central command trampoline that handles ordinary SEV results, buffer-expansion requests, and multi-step SPDM request/response exchanges.

## Control Flow
- `sev_tio_init_locked()` issues `SEV_CMD_TIO_STATUS`, validates the returned status page, and, if needed, issues `SEV_CMD_TIO_INIT` before re-reading status.
- Device creation allocates a firmware-owned device-context SLA and an SNP firmware page, then issues `SEV_CMD_TIO_DEV_CREATE`.
- Connection allocates SPDM request/response/scratch/output buffers, initializes the `spdm_ctrl`, and issues `SEV_CMD_TIO_DEV_CONNECT`. If firmware returns `SEV_RET_SPDM_REQUEST`, `sev_tio_do_cmd()` captures the original command, exposes request/response buffers to DOE transport, and expects `sev_tio_continue()` to feed responses back until success.
- `sev_tio_do_cmd()` also handles `SEV_RET_EXPAND_BUFFER_LENGTH_REQUEST` by expanding firmware-owned output and scratch buffers, then retrying the command.
- Reclaim tears down device-context state, releases firmware pages, and frees SPDM-control buffers regardless of command success.

## Dependencies
- Uses SEV command execution through `sev_do_cmd()` / `__sev_do_cmd_locked()`.
- Depends on SNP page-state helpers such as `rmp_make_private()`, `snp_reclaim_pages()`, and `snp_alloc_firmware_page()`.
- Shares TIO status and control data structures with `sev-dev-tio.h` and the higher-level TSM integration in `sev-dev-tsm.c`.

## Integration Points
- Called from `sev-dev-tsm.c` in response to PCI TSM connect/disconnect flows.
- Uses `struct tsm_dsm_tio` as the persistent per-device state shared with the PCI TSM side.
- The request/response buffers are explicitly designed to be consumed by DOE-based SPDM transport logic outside this file.

## Risks
- The SLA buffer model is subtle: scatter pages, encryption metadata, buffer headers, and data object headers must all stay consistent for firmware and DOE consumers.
- Buffer-expansion and SPDM continuation paths mutate persistent per-device state; failed cleanup could strand firmware-owned pages or leave a partially active command continuation.
- Several paths assume page-size and alignment invariants and use WARN-based checks rather than always-fatal validation.

## Test/Build Signals
- `sev_tio_cmd_buffer_len()` provides a compact build/runtime coverage map of supported TIO commands in this file.
- Runtime traces such as buffer-expansion notices and SPDM-related return codes are key observability points.
- This file is only meaningfully exercised when `CONFIG_PCI_TSM`/SEV-TIO plumbing is present and SNP firmware supports the feature.
