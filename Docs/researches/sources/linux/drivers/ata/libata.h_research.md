# Research: sources/linux/drivers/ata/libata.h

## Purpose
`libata.h` is the internal cross-file header for the libata subsystem. It collects shared constants, inline helpers, compile-time feature stubs, and the function declarations that let the libata implementation units call each other without exposing those details as the public `<linux/libata.h>` API.

## Important APIs/Data Structures
- Global identifiers and configuration:
  - `DRV_NAME`, `DRV_VERSION`
  - transfer-limit selectors such as `ATA_DNXFER_PIO`, `ATA_DNXFER_DMA`, `ATA_DNXFER_FORCE_PIO`, and `ATA_DNXFER_QUIET`
  - `ATA_PORT_TYPE_NAME`
- Inline helpers:
  - `ata_sstatus_online()`
  - `ata_dev_is_zac()`
  - `ata_port_eh_scheduled()`
  - config-gated stubs such as `ata_force_cbl()`, `sata_down_spd_limit()`, `ata_eh_get_ncq_success_sense()`, and ACPI/PMP/ZPODD no-op wrappers.
- Cross-file declarations span major libata areas:
  - core command/taskfile helpers (`ata_tf_to_lba()`, `ata_build_rw_tf()`, `ata_exec_internal()`, `ata_qc_issue()`, `ata_qc_free()`)
  - device configuration and identify handling
  - SCSI bridge entry points from `libata-scsi.c`
  - EH entry points from `libata-eh.c`
  - SATA PMP helpers
  - SFF init/flush helpers
  - ZPODD hooks
- The header also exposes global toggles such as `atapi_passthru16`, `libata_fua`, `libata_noacpi`, `libata_allow_tpm`, and exported device types like `ata_port_type`.

## Control Flow
- The header itself has no runtime logic beyond a handful of inline predicates and feature-gated stub functions.
- Its practical control-flow role is architectural: it defines which internal services are expected to be callable across compilation units and which become no-ops when optional subsystems are disabled by Kconfig.
- The inline helpers guide common branching decisions across libata, for example whether a SATA status register indicates an online link, whether a device should be treated as zoned, and whether error handling is already pending.

## Dependencies
- Depends on core libata type definitions from the public libata headers included before or alongside it.
- Encodes Kconfig-dependent interfaces for `CONFIG_ATA_FORCE`, `CONFIG_SATA_HOST`, `CONFIG_ATA_ACPI`, `CONFIG_SATA_PMP`, `CONFIG_ATA_SFF`, and `CONFIG_SATA_ZPODD`.
- Serves as the internal dependency hub for multiple implementation files such as `libata-scsi.c`, `libata-sff.c`, `libata-transport.c`, and `libata-zpodd.c`.

## Integration Points
- Every file in this work item includes or relies on declarations from `libata.h`, making it the glue layer for command translation, EH, transport registration, SFF execution, and optional ZPODD support.
- The Kconfig-based inline stubs are important integration points because they let callers write straight-line code while compiling out unsupported features cleanly.
- External device-management paths also depend on globals declared here, such as `libata_allow_tpm` for pass-through security filtering and `ata_port_type` for transport device typing.

## Risks
- Because this header centralizes internal declarations, signature drift between prototypes and implementations can break wide portions of the subsystem.
- The feature-gated stub pattern is convenient but can hide missing runtime support if callers forget that a helper may compile to a silent no-op or `-EINVAL`/`-EOPNOTSUPP`.
- Inline helpers like `ata_dev_is_zac()` and `ata_port_eh_scheduled()` encode subsystem policy in one place; semantic changes there affect many call sites at once.

## Test/Build Signals
- Build success across different Kconfig combinations is the primary signal for this header: each config-gated declaration/stub pair must type-check and link correctly.
- Runtime signals are indirect and appear in all libata subsystems using these declarations, especially SCSI translation, EH dispatch, transport registration, SATA PMP behavior, and ZPODD enablement.
- Good validation includes compiling with optional features both enabled and disabled to ensure the stubbed paths still satisfy callers cleanly.
