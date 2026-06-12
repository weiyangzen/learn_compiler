# Research: sources/linux/drivers/ata/libahci.c

## Purpose
`libahci.c` is the shared AHCI engine for libata. It abstracts AHCI host/port register programming, DMA engine management, FIS receive setup, resets, interrupt handling, enclosure-management messaging, link power management, port multiplier support, command preparation/completion, and host activation. Platform or PCI-specific AHCI drivers build on this file by supplying an `ahci_host_priv` with MMIO, flags, and optional overrides.

## Important APIs and Data Structures
- `struct ata_port_operations ahci_ops` and `ahci_pmp_retry_srst_ops`: the core AHCI operation tables exported to concrete drivers.
- Sysfs groups:
  - `ahci_shost_groups`
  - `ahci_sdev_groups`
  These expose host caps/version, port command state, enclosure-management buffers, LPM policy, and software activity controls.
- Host/port configuration helpers:
  - `ahci_save_initial_config()`
  - `ahci_reset_controller()`
  - `ahci_init_controller()`
  - `ahci_print_info()`
- Engine and PHY state helpers:
  - `ahci_start_engine()` / `ahci_stop_engine()`
  - `ahci_start_fis_rx()` / `ahci_stop_fis_rx()`
  - `ahci_set_lpm()`
  - `ahci_set_aggressive_devslp()`
  - `ahci_enable_fbs()` / `ahci_disable_fbs()`
- Command and reset paths:
  - `ahci_qc_prep()`
  - `ahci_qc_issue()`
  - `ahci_qc_fill_rtf()` / `ahci_qc_ncq_fill_rtf()`
  - `ahci_do_softreset()` / `ahci_do_hardreset()`
  - `ahci_error_handler()`
- Interrupt paths:
  - `ahci_handle_port_intr()`
  - `ahci_single_level_irq_intr()`
  - `ahci_multi_irqs_intr_hard()`
  - `ahci_error_intr()`
- Private state expected from `ahci.h`:
  - `struct ahci_host_priv`
  - `struct ahci_port_priv`
  - `struct ahci_em_priv`

## Control Flow
Controller bring-up usually starts with `ahci_save_initial_config()`, which forces AHCI mode on, snapshots host capabilities/version/implemented ports, applies host-flag fixups such as disabling 64-bit DMA or NCQ, preserves per-port `PORT_CMD` capability bits, and installs default callbacks for engine start/stop and IRQ handling. `ahci_reset_controller()` then issues a global HBA reset unless `skip_host_reset` is set, restores saved configuration when allowed, and leaves the controller in AHCI mode.

`ahci_init_controller()` iterates over every allocated port, deinitializes any active engine state, clears pending SError and interrupt status, and finally enables host interrupts in `HOST_CTL`. Per-port allocation later happens in `ahci_port_start()`, which allocates coherent DMA memory for command slots, FIS receive areas, and command tables, detects FIS-based switching capability, sets up per-port interrupt masks, and resumes the port through `ahci_port_resume()`.

Normal I/O submission goes through `ahci_qc_prep()`, which builds a command FIS, optional ATAPI CDB, and scatter-gather list in the port's command table, then writes the command slot header through `ahci_fill_cmd_slot()`. `ahci_qc_issue()` records the active link, updates `SCR_ACT` for NCQ, optionally retargets the FBS device selector, and sets the corresponding bit in `PORT_CMD_ISSUE`.

Completion and error handling are interrupt-driven. `ahci_single_level_irq_intr()` reads `HOST_IRQ_STAT`, masks it with the implemented-port bitmap, and dispatches to `ahci_handle_port_intr()`. Each port interrupt acknowledges `PORT_IRQ_STAT`, handles async notification if an SDB FIS indicates it, completes any finished commands through `ahci_qc_complete()`, and routes error-bearing interrupts into `ahci_error_intr()`. The error path clears SError, charges device/host bus/interface faults into libata EH state, handles BAD_PMP and unknown FIS cases, and then freezes or aborts the port so libata error handling can recover it.

Reset handling uses polled internal commands and direct register sequencing. `ahci_do_softreset()` may kick the DMA engine, temporarily disable FBS for PMP links, issue two H2D register FISes with and without `ATA_SRST`, and then wait for readiness via a callback. `ahci_do_hardreset()` stops the engine, clears stale D2H FIS state, clears pending interrupts, performs `sata_link_hardreset()`, and restarts the engine before classifying the device.

Power management is layered into the same engine paths. `ahci_set_lpm()` coordinates software policy, SCR writes, AHCI ALPM bits, `PHYRDY` interrupt masking, and DEVSLP aggressiveness. `ahci_port_suspend()` deinitializes the port, possibly powers it down, accounts for s2idle/DEVSLP timing, and drops the runtime-PM reference. `ahci_port_resume()` reacquires runtime power, powers the link up, starts FIS receive and the DMA engine, and restores PMP state.

## Dependencies
- libata core types and helpers for ATA EH, PMP, scatter-gather, FIS conversion, and SCSI integration.
- AHCI register definitions and private structs from `ahci.h`.
- Linux DMA API for coherent command/FIS memory.
- Runtime PM, interrupt APIs, timers, and sysfs device attributes.
- Optional PM behavior under `CONFIG_PM`.

## Integration Points
- Exported symbols are intended for reuse by bus-specific drivers: `ahci_ops`, `ahci_pmp_retry_srst_ops`, `ahci_host_activate()`, `ahci_reset_controller()`, `ahci_init_controller()`, `ahci_print_info()`, `ahci_save_initial_config()`, `ahci_port_resume()`, and others.
- Concrete AHCI drivers supply `ahci_host_priv` fields such as `mmio`, `irq`, `flags`, optional `saved_cap`/`saved_port_map`, and optional custom `irq_handler`, `start_engine`, `stop_engine`, or IRQ-vector callbacks.
- Sysfs attributes wire AHCI capabilities and enclosure-management state into the SCSI host and device model.
- Port multiplier support is integrated via FBS, BAD_PMP interrupt handling, and alternate reset logic.

## Risks
- This file mixes many hardware feature families in one engine: ALPM, DEVSLP, FBS, PMP, enclosure management, NCQ, and multi-MSI. Flag mismatches in `ahci_host_priv` can materially alter controller behavior.
- Several recovery paths stop and restart the DMA engine. If a platform-specific driver provides broken overrides for `start_engine` or `stop_engine`, error handling and reset semantics degrade immediately.
- Register values such as `HOST_CAP`, `HOST_PORTS_IMPL`, and per-port `PORT_CMD` capabilities are rewritten after reset; platforms that incorrectly mark registers as writable or rely on firmware side effects can be fragile.
- Interrupt logic assumes precise acknowledgement ordering, especially for level-triggered `HOST_IRQ_STAT`; incorrect port-map setup or dummy-port handling can produce spurious or screaming IRQ behavior.
- DEVSLP and ALPM code intentionally changes power state policy at both host and device layers, so timing/feature-reporting bugs can become link loss or wake failures rather than simple performance issues.

## Test and Build Signals
- The file exports a large number of reusable symbols, indicating it is expected to link under multiple AHCI front-end drivers rather than function only as a standalone module.
- `module_param` controls (`skip_host_reset`, `ignore_sss`, `ahci_em_messages`, `devslp_idle_timeout`) provide direct runtime toggles for exercising reset and power-management branches.
- `CONFIG_PM` materially changes the operation table by adding suspend/resume hooks.
- Runtime diagnostics are rich: capability fixup logs, reset failures, engine-stop failures, FBS enable/disable messages, and sysfs-visible host registers all act as validation signals for the paths implemented here.
