# Research: sources/linux/drivers/scsi/stex.c

## Purpose
`stex.c` is the Linux SCSI low-level driver for Promise Technology SuperTrak EX/SX/SymplyStor PCI RAID controllers. It binds PCI device IDs to controller families, allocates a SCSI host, negotiates a controller/firmware mailbox handshake, translates SCSI commands into Promise request frames, processes completion/status frames, and implements reset, shutdown, suspend, and resume paths.

## Important APIs/Data Structures
The main host state is `struct st_hba`, containing MMIO base, coherent DMA mailbox memory, request/status ring indices, controller type, pending `struct st_ccb` array, workqueue state, and controller-specific function pointers. `struct st_ccb` links one SCSI command to its request frame, sense buffer, SG count, and completion status. Wire formats include `struct req_msg`, `struct status_msg`, `struct st_msg_header`, `struct handshake_frame`, `struct st_sgitem`, and `struct st_ss_sgitem`.

The SCSI integration is `driver_template`, with `stex_queuecommand`, `stex_sdev_configure`, `stex_abort`, `stex_reset`, and `stex_biosparam`. PCI integration uses `stex_pci_tbl`, `stex_probe`, `stex_remove`, `stex_shutdown`, `stex_suspend`, and `stex_resume`. `stex_card_info[]` parameterizes max IDs/LUNs/channels, request sizes, and normal versus SS request/SG/send methods by controller family.

## Control Flow
Module init registers `stex_pci_driver`. Probe enables PCI bus mastering, maps BAR0, sets a 64-bit or 32-bit DMA mask, allocates coherent rings/status/copy memory, creates CCBs and a reset workqueue, requests IRQ/MSI, performs `stex_handshake`, adds the SCSI host, and scans. Queueing validates management/console special cases, handles local responses for some inquiry/mode/version commands, allocates the next request slot, fills target/lun/CDB/data direction, maps scatter-gather DMA, and sends through either `stex_send_cmd` or `stex_ss_send_cmd`.

Interrupts read outbound doorbells or scratch registers, acknowledge hardware, and call `stex_mu_intr` or `stex_ss_mu_intr`. Completion code walks status entries, validates tags and payload sizes, copies returned data or sense, unmaps DMA, translates SRB/SCSI status to Linux command result, and calls `scsi_done`. Reset flow serializes via `mu_status` and `reset_waitq`, uses family-specific hard/soft reset methods, completes outstanding commands abnormally, and re-handshakes.

## Dependencies
This file depends on PCI, coherent DMA, IRQ/MSI, workqueues, reboot notifiers, SCSI midlayer APIs, scatter-gather DMA helpers, and block queue timeout helpers. Hardware access is through `readl`/`writel` offsets defined in this file. The Promise-specific firmware protocol is encoded locally in constants and packed-ish request/status structures.

## Integration Points
The driver is exposed as a PCI SCSI host module named `stex`. The SCSI midlayer calls queueing, abort, host reset, device configure, and BIOS geometry hooks. PCI core calls probe/remove/shutdown/PM hooks. Reboot notification sets `S6flag`, which changes shutdown behavior for PM-capable SS/P3 controllers. Firmware events can queue `reset_work`.

## Risks
The file has very hardware-sensitive ring index, status, and mailbox semantics; off-by-one errors around `rq_count+1`/`sts_count+1` would corrupt coherent ring state. Several operations run under `host_lock`, so blocking or callback ordering mistakes can deadlock. Completion trusts firmware tags after bounds checks but still shares CCB slots with abort/reset paths. Controller-family branching is dense; changing common code may break SS/P3/Yosemite behavior differently. DMA mapping failures are handled with `BUG_ON(nseg < 0)`, making malformed DMA setup fatal.

## Test/Build Signals
Build coverage comes from compiling the `stex` PCI SCSI driver with SCSI, PCI, DMA, and module support enabled. Runtime signals include probe logs with driver version, successful `scsi_add_host`/`scsi_scan_host`, IRQ registration, successful handshake, and clean suspend/resume/shutdown. Error-path validation should exercise invalid tags/status sizes, abort lost-interrupt behavior, reset request doorbells, MSI and INTx modes, and at least one normal and one SS/P3 controller family.
