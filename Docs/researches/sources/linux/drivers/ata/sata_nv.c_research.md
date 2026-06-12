# Research: sources/linux/drivers/ata/sata_nv.c

## Purpose

`sata_nv.c` is the libata driver for NVIDIA nForce SATA controllers across several hardware generations. It supports multiple programming models inside one file: classic BMDMA/SFF operation for generic and NF2/NF3 hardware, CK804-style register blocks, ADMA for controllers that can offload tagged command submission, and SWNCQ for MCP5x devices that emulate NCQ behavior in software. The driver’s job is to choose the right mode per chipset, wire libata operations to the correct interrupt/reset path, and manage several controller-specific quirks around hotplug, ATAPI, DMA masks, and reset behavior.

## Important APIs And Data Structures

- `struct nv_host_priv` stores the selected controller type.
- `struct nv_adma_prd` and `struct nv_adma_cpb` describe the ADMA scatter-gather and command parameter block formats used by CK804/MCP04-class advanced DMA hardware.
- `struct nv_adma_port_priv` holds per-port ADMA state: coherent CPB/APRD memory, MMIO block pointers, mode flags, and remembered DMA mask.
- `struct nv_swncq_port_priv` holds SWNCQ state, including per-tag PRD storage, active tag bookkeeping, defer queue, interrupt/FIS tracking bitmaps, and software NCQ state flags.
- `struct defer_queue` is a small ring used to queue NCQ commands that cannot yet be issued because one is already in flight in SWNCQ mode.
- `nv_port_info[]` and `nv_pi_priv` bind each hardware family to an operation table and a matching SCSI host template.

Central APIs by mode:

- Generic/BMDMA path: `nv_generic_interrupt()`, `nv_nf2_interrupt()`, `nv_ck804_interrupt()`, `nv_scr_read()`, `nv_scr_write()`, `nv_hardreset()`, and the variant-specific freeze/thaw helpers.
- ADMA path: `nv_adma_port_start()`, `nv_adma_qc_prep()`, `nv_adma_qc_issue()`, `nv_adma_interrupt()`, `nv_adma_error_handler()`, and `nv_adma_sdev_configure()`.
- SWNCQ path: `nv_swncq_port_start()`, `nv_swncq_qc_prep()`, `nv_swncq_qc_issue()`, `nv_swncq_interrupt()`, `nv_swncq_host_interrupt()`, and `nv_swncq_error_handler()`.

Module parameters `adma`, `swncq`, and `msi` let runtime configuration choose ADMA, SWNCQ, or MSI when the hardware supports them.

## Control Flow

Probe flow:

1. `nv_init_one()` first verifies the device looks like NVIDIA SATA rather than an IDE function by checking that all six PCI BARs are present.
2. It chooses the effective host type from the PCI ID plus module parameters. `CK804` can be promoted to `ADMA`, and `MCP5x` can be promoted to `SWNCQ`.
3. `ata_pci_bmdma_prepare_host()` allocates the libata host and base BMDMA resources. The driver then allocates `nv_host_priv`, maps BAR 5, and assigns SCR windows for port 0 and port 1.
4. CK804-and-later hardware gets SATA-space enablement in PCI config space. ADMA hosts run `nv_adma_host_init()`, while SWNCQ hosts run `nv_swncq_host_init()`.
5. If requested, MSI is enabled, then `ata_pci_sff_activate_host()` attaches the chosen IRQ handler and SCSI host template.

Reset and freeze/thaw flow:

- `nv_hardreset()` intentionally avoids normal hardreset during boot or on occupied ports because NVIDIA hardware has several signature-acquisition and link-bring-up problems. It prefers resuming the link during boot-time probing and returns `-EAGAIN` so libata falls back to softreset-driven identification.
- `nv_nf2_freeze()/thaw()`, `nv_ck804_freeze()/thaw()`, and `nv_mcp55_freeze()/thaw()` each program a different interrupt-enable layout depending on chipset family.

ADMA flow:

1. `nv_adma_port_start()` temporarily drops the DMA mask to 32-bit so libata can allocate legacy BMDMA resources for ATAPI fallback, then raises it for CPB/APRD allocation and initializes the ADMA control block.
2. `nv_adma_sdev_configure()` decides per attached SCSI device whether the port can stay in ADMA mode. ATAPI devices force register-mode/BMDMA fallback and may force the whole PCI device’s DMA mask back to 32-bit because both ports share the same mapping device.
3. `nv_adma_qc_prep()` either falls back to legacy BMDMA preparation or fills a CPB, embeds the taskfile through `nv_adma_tf_to_cpb()`, and adds inline or external APRD entries.
4. `nv_adma_qc_issue()` switches between register mode and ADMA mode, enforces a delay when toggling between NCQ and non-NCQ traffic, and appends the command tag to the ADMA engine.
5. `nv_adma_interrupt()` checks legacy IRQ state, ADMA notifier bits, and ADMA status. It freezes on timeout/hotplug/SError conditions, decodes completed CPBs with `nv_adma_check_cpb()`, and completes multiple queued commands at once.
6. `nv_adma_error_handler()` forces the port back into register mode, invalidates all CPBs, resets the ADMA channel, and then lets libata BMDMA error handling recover the link.

SWNCQ flow:

1. `nv_swncq_port_start()` allocates fallback BMDMA resources plus per-tag PRD memory and MMIO pointers for SActive, per-port IRQ status, and tag reporting.
2. `nv_swncq_qc_issue()` submits non-NCQ commands through normal BMDMA and serializes NCQ-like commands through software bookkeeping. If one is active, later commands are deferred in `defer_queue`.
3. `nv_swncq_host_interrupt()` analyzes MCP55-specific FIS event bits: hotplug, backout, SDBFIS, DH Reg FIS, and DMA Setup FIS.
4. `nv_swncq_dmafis()` programs the BMDMA engine for the tag identified by hardware.
5. `nv_swncq_sdbfis()` reconciles SActive, the software active bitmap, and queued-command completion; it may reissue a command if the controller backed out before proper DH Reg FIS acknowledgement.
6. Errors or inconsistent FIS sequences trigger `nv_swncq_error_handler()`, which tears down SWNCQ state and requests EH reset.

## Dependencies

- libata core, libata BMDMA/SFF helpers, and NCQ-aware SCSI groups from `ata_ncq_sdev_groups`.
- Linux PCI configuration access and coherent DMA APIs.
- Tracepoints from `trace/events/libata.h` are used on the SWNCQ path for taskfile loading and execution visibility.
- Multiple PM-gated callbacks exist behind `CONFIG_PM` and `CONFIG_PM_SLEEP`.

## Integration Points

- The file is tightly integrated with libata through multiple `ata_port_operations` tables, each selected at probe time by chipset family.
- SCSI integration differs by mode. ADMA and SWNCQ provide deeper queueing host templates with NCQ queue-depth control, while generic modes use the standard BMDMA host template.
- The driver interacts heavily with PCI config space to enable SATA space, ADMA, SWNCQ, MSI, and port-specific mode bits.
- Upper-layer device discovery affects controller mode. For example, an ATAPI device on one ADMA port can force shared DMA-mask changes for the entire PCI function.

## Risks

- This is effectively several drivers in one file. Generic BMDMA, ADMA, and SWNCQ paths have different memory models, interrupt contracts, and recovery logic, so shared changes are high risk.
- Reset handling is intentionally nonstandard and quirk-driven. Returning `-EAGAIN` from `nv_hardreset()` is part of the design, not an error, so generic cleanup could break probing.
- ADMA mode-switching between register mode and queued mode is delicate. Reading taskfiles or issuing passthrough/internal commands at the wrong time can abort outstanding work.
- SWNCQ reconstructs NCQ semantics in software from a stream of different FIS-related interrupts. The bookkeeping around `qc_active`, `defer_queue`, `dhfis_bits`, `dmafis_bits`, and `sdbfis_bits` is particularly concurrency-sensitive.
- The shared PCI DMA mask logic in ADMA mode means one port’s attached device type can affect the other port’s DMA behavior.

## Test/Build Signals

- The file builds as a PCI libata driver with optional PM resume handlers and module parameters for ADMA, SWNCQ, and MSI selection.
- Build coverage should include configs with and without PM. Runtime coverage needs multiple chipset families because the code paths are materially different.
- Useful validation cases include generic BMDMA I/O, CK804 ADMA NCQ traffic, ATAPI fallback on ADMA-capable hardware, MCP55 hotplug under SWNCQ, suspend/resume, and boot-time probing with both empty and occupied ports.
- Strong runtime signals come from log messages emitted in ADMA timeout/CPB-failure paths, SWNCQ FIS-sequencing errors, and notices such as “Using ADMA mode”, “Using SWNCQ mode”, or queue-depth downgrades for Maxtor drives.
