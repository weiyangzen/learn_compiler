# Research: sources/linux/drivers/scsi/atp870u.c

## Purpose

`atp870u.c` is the PCI SCSI host driver for ACARD/ARTOP AEC-671x, AEC-67160, and AEC-67162 adapters. It owns PCI probing, adapter initialization for multiple chip generations, interrupt processing, SCSI command queueing, DMA PRD programming, device scanning/negotiation, abort diagnostics, BIOS geometry, and module registration.

## Important APIs/Data Structures

- `atp870u_template` advertises the driver to the SCSI mid-layer, including `queuecommand`, abort handler, proc info, queue depth, scatter-gather limit, and max sectors.
- `atp870u_id_table` binds supported ARTOP PCI device IDs.
- `atp870u_intr_handle()` is the shared IRQ handler.
- `atp870u_queuecommand_lck()` enqueues SCSI commands into the driver's per-channel circular queue.
- `send_s870()` dequeues commands, builds PRD entries, programs command/DMA registers, and starts controller work.
- `atp870_init()`, `atp880_init()`, and `atp885_init()` initialize chip-specific register layout and scanning behavior.
- `atp870u_init_tables()` and `atp870u_free_tables()` manage coherent PRD tables per channel/target.

## Control Flow

Probe enables the PCI function, checks a 32-bit DMA mask, requests I/O regions, allocates a `Scsi_Host` with embedded `struct atp_unit`, initializes per-target PRD tables, selects chip-specific initialization based on PCI device ID, requests a shared IRQ, registers the SCSI host, and scans targets.

Queueing validates the channel, rejects inactive targets with `DID_BAD_TARGET`, advances the per-channel circular queue, handles full queues as `DID_BUS_BUSY`, stores the command, and calls `send_s870()` if hardware and driver state are idle. `send_s870()` prevents recursive sends with `in_snd`, handles disconnected/reselected command state via `last_cmd`, selects the next queued command, prepares transfer length and PRD state from the SCSI buffer, writes adapter registers, and starts execution.

Interrupt flow identifies which channel raised an interrupt, records in-interrupt state, reads status and target ID, updates transfer accounting, completes commands or prepares reconnect state, clears hardware interrupt/DMA bits, and may call `send_s870()` to continue draining queued work.

## Dependencies

The driver uses PCI, I/O port, coherent DMA, interrupt, delay, spinlock, proc/seq, and SCSI mid-layer APIs. It depends on `atp870u.h` for `struct atp_unit` and constants. It also relies on ARTOP PCI IDs from kernel PCI headers and low-level port I/O through `inb/outb/inw/outw/inl/outl`.

## Integration Points

The SCSI mid-layer integrates through `DEF_SCSI_QCMD`, `scsi_done`, `scsi_add_host()`, `scsi_scan_host()`, and `scsi_remove_host()`. The PCI subsystem integrates through `module_pci_driver()`, `pci_request_regions()`, `pci_set_master()`, and device ID matching. DMA integration uses per-target coherent PRD pages and the SCSI buffer/scatterlist information supplied by each `scsi_cmnd`.

## Risks

- The driver uses many literal hardware register offsets and generation-specific paths, so small register-programming mistakes are difficult to validate without hardware.
- Command queue state is hand-rolled with `quhd`, `quend`, `last_cmd`, `working`, `in_snd`, and `in_int`; correctness depends on host-lock and interrupt ordering.
- The abort handler prints state and returns `SUCCESS`, while comments note it does not leave the device clean. That is a behavioral risk for error recovery.
- PRD tables are allocated for every channel/target pair up front. Allocation failure unwinds correctly, but memory pressure at probe can prevent device use.
- The source is old-style and contains dense control flow, making static review and modernization risky.

## Test/Build Signals

Useful build signals are successful compilation with PCI and SCSI enabled, no DMA API warnings, and correct module device table generation. Runtime signals are PCI probe success for each chip family, interrupt sharing behavior, SCSI scan detecting expected narrow/wide targets, scatter-gather read/write traffic, disconnect/reconnect behavior, and remove-path cleanup without IRQ or DMA leaks.
