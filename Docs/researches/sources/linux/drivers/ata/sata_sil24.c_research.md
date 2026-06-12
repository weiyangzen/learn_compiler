# Research: sources/linux/drivers/ata/sata_sil24.c

## Purpose

`sata_sil24.c` drives the newer Silicon Image 3124/3132/3131 SATA-II controllers. Unlike older BMDMA-based hosts, these parts use per-command PRBs and SGEs, support NCQ and port multipliers, and require a more elaborate interrupt and reset model. The file bridges that hardware model into libata.

## Important APIs And Data Structures

- `struct sil24_prb`, `struct sil24_sge`, `struct sil24_ata_block`, `struct sil24_atapi_block`, and `union sil24_cmd_block` define the DMA command format written to coherent memory.
- `struct sil24_port_priv` stores the coherent command-block page and the `do_port_rst` flag used by recovery logic.
- `sil24_ops` provides `qc_defer`, `qc_prep`, `qc_issue`, `qc_fill_rtf`, reset hooks, PMP attach/detach, error handling, and `port_start`.
- `sil24_qc_defer()` enforces exclusive execution for commands that would otherwise trigger the LRAM corruption erratum.
- `sil24_qc_prep()` builds PRBs/CDBs/SGEs for ATA, ATAPI, DMA, and NCQ commands; `sil24_qc_issue()` then writes the command-block DMA address into the activation register pair.
- `sil24_error_intr()` decodes port interrupt/error state, maps hardware command errors through `sil24_cerr_db`, and chooses between abort and freeze.
- `sil24_init_port()`, `sil24_softreset()`, `sil24_hardreset()`, and `sil24_pmp_hardreset()` implement this controller's multi-stage reset flow.

## Control Flow

1. `sil24_init_one()` validates the command-block size assumption, enables the PCI device, maps host and port BARs, applies the PCI-X IRQ-loss erratum test, allocates the libata host for 1/2/4 ports, enables 64-bit DMA, tunes PCIe read request size, initializes controller registers, optionally enables MSI, and activates the host.
2. `sil24_port_start()` allocates a full page of coherent command blocks for up to 31 tags and stores it in `struct sil24_port_priv`.
3. On each command, libata first calls `sil24_qc_defer()` for erratum-aware scheduling, then `sil24_qc_prep()` to fill the command block, then `sil24_qc_issue()` to activate the hardware slot.
4. Completion interrupts flow through `sil24_interrupt()` and `sil24_host_intr()`. Normal completions go through `ata_qc_complete_multiple()`, while attention/error bits route to `sil24_error_intr()`.
5. Recovery flows use `sil24_init_port()` to re-arm a port, `sil24_hardreset()` to perform device or full port reset when needed, and `sil24_error_handler()` to hand off PMP-aware recovery to `sata_pmp_error_handler()`.
6. PMP plug/unplug paths call `sil24_pmp_attach()` and `sil24_pmp_detach()`, which toggle controller PMP mode and include a Marvell multiplier NCQ quirk.

## Dependencies

- Depends heavily on libata advanced features: NCQ, PMP, asynchronous notification, and libata EH.
- Uses PCI and DMA APIs, including 64-bit coherent DMA and optional MSI.
- Integrates with SCSI queue-depth configuration through `sil24_sht`.
- Assumes a page-sized `union sil24_cmd_block`; the file contains an explicit link-time marker to catch layout drift.

## Integration Points

- Exposes richer SATA features than older drivers: NCQ, PMP, ACPI SATA support, and async notification.
- PCI IDs select 4-port, 2-port, or 1-port behavior by encoding port count into the `ata_port_info` flags.
- The `msi` module parameter changes interrupt delivery strategy and is part of the user-visible integration surface.

## Risks

- This file is errata-heavy. Exclusive-command scheduling, PCI-X IRQ-loss mitigation, PMP DMA context-switch handling, and LRAM read restrictions are all correctness-critical.
- Error handling is complex because the controller can report errors at port, slot, PMP, or PCI transport layers; wrong classification can cause endless resets or data loss.
- The driver relies on coherent-memory layout and tag arithmetic matching hardware assumptions exactly.
- PMP support multiplies concurrency and reset complexity, especially around active-link accounting and `do_port_rst`.

## Test/Build Signals

- Built as the Silicon Image SATA-II PCI driver in `drivers/ata`.
- Important runtime signals are successful multi-tag DMA/NCQ operation, PMP attach/detach, MSI enable logs when requested, and clean recovery from injected link or DMA faults.
- Coverage should include PCI-X and PCIe variants, ATAPI, NCQ, suspend/resume, and at least one PMP configuration because those paths have dedicated quirks.
