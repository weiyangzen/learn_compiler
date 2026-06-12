# Research: sources/linux/drivers/scsi/megaraid.c

## Purpose
`megaraid.c` is the legacy LSI Logic MegaRAID PCI SCSI driver. It probes supported AMI/Intel MegaRAID controllers, configures mailbox communication, translates SCSI commands into firmware mailbox and passthrough commands, manages SCB pools and scatter-gather DMA, handles interrupts/completions, exposes a privileged ioctl interface, creates optional procfs diagnostics, and flushes controller caches during shutdown.

## Important APIs/Data Structures
The driver state is `adapter_t` from `megaraid.h`, stored in `Scsi_Host->hostdata` and global arrays such as `hba_soft_state[]`. `scb_t` is the SCSI control block allocated from `adapter->free_list`, queued on `pending_list`, completed through `completed_list`, and indexed by firmware command ID. `mbox_t`/`mbox64_t` hold the firmware mailbox, with `mega_setup_mailbox()` creating aligned coherent storage and registering it for I/O-mapped controllers.

The SCSI host template `megaraid_template` supplies `megaraid_queue`, BIOS geometry, abort/reset handlers, queue limits, SG table size, and command-private storage. Module parameters bound command-per-LUN, max sectors per I/O, and mailbox busy wait.

Major functional APIs include `mega_build_cmd()`, `mega_prepare_passthru()`, `mega_prepare_extpassthru()`, `mega_build_sglist()`, `issue_scb()`, `issue_scb_block()`, `mega_cmd_done()`, `mega_internal_command()`, `megadev_ioctl()`, `megaraid_probe_one()`, and `megaraid_remove_one()`.

## Control Flow
`megaraid_probe_one()` enables the PCI device, validates signatures for ambiguous Intel IDs, detects 64-bit support, maps I/O or memory BARs, allocates a SCSI host and coherent command buffer, allocates SCB storage, requests an IRQ, sets up the mailbox, queries adapter/product information, applies firmware-specific warnings/workarounds, enumerates RAID/SCSI channel roles, finds boot drive ordering, detects random logical-drive deletion support, initializes SCBs and internal-command synchronization, registers procfs, adds the host, and scans.

`megaraid_queue_lck()` takes the adapter lock, asks `mega_build_cmd()` to translate a SCSI command, queues the resulting SCB, and runs the pending queue unless the adapter is quiescent. Logical-drive commands are validated for LUN 0, mapped to a logical-drive number with boot-drive and deletion adjustments, and converted into direct read/write mailbox commands or passthrough for inquiry/capacity. Physical-device commands become regular or extended passthrough commands. Some commands, such as TEST_UNIT_READY or MODE_SENSE in non-cluster paths, complete immediately without firmware I/O.

`issue_scb()` waits briefly for a free mailbox, copies the SCB mailbox payload, assigns the command ID, increments pending count, sets 64-bit transfer fields when needed, marks the SCB issued, and rings the controller via memory-mapped doorbell or I/O port command. Interrupt handlers differ for I/O-mapped and memory-mapped controllers but both collect completed command IDs/status, acknowledge firmware, call `mega_cmd_done()`, finish completed SCSI commands with `mega_rundoneq()`, and restart pending work.

`mega_cmd_done()` handles internal command completion, abort/reset-marked SCBs, passthrough sense copying, status-to-SCSI-result translation, DMA unmapping, SCB recycling, and enqueueing commands for `scsi_done()`. Abort/reset paths can only reclaim SCBs still owned by the driver; firmware-owned requests must complete later.

The ioctl path requires `CAP_SYS_ADMIN`, serializes with `megadev_mutex`, translates older MIMD requests to internal NIT-style structures, supports driver/controller queries, and issues synchronous mailbox or passthrough commands through coherent DMA buffers. Logical-drive delete quiesces the adapter, waits for outstanding commands, performs delete, rewrites pending logical-drive IDs if needed, and resumes the queue.

Removal removes the SCSI host, calls shutdown cache flush, releases IRQ/BAR/proc/DMA/SCB resources, drops the host, and disables PCI. Shutdown flushes adapter and disk caches with blocking mailbox commands and waits deliberately.

## Dependencies
The file depends on Linux PCI, DMA coherent allocation, interrupts, procfs/seq_file, user access, completion, mutex, reboot/shutdown, SCSI core/error handling/TCQ/CAM helpers, and definitions from `megaraid.h`.

## Integration Points
It registers the PCI driver `"megaraid_legacy"` for AMI MegaRAID PCI IDs and a character major named `"megadev_legacy"` for private management ioctls. It integrates with SCSI command submission/completion, error handling, procfs diagnostics under `/proc/megaraid/hbaN`, and firmware mailbox protocols for inquiry, configuration, deletion, cache flush, channel classification, and passthrough device commands.

## Risks
The driver uses global HBA arrays and a global `hba_count`, so hotplug ordering and removal must remain consistent. Mailbox busy waits and polling loops can spin if firmware stops responding. The ioctl interface copies user-provided mailbox and passthrough structures into DMA buffers and deliberately rejects some extended/64-bit passthrough forms, but remains a broad privileged firmware command surface. Random logical-drive deletion quiesces the adapter with second-long sleeps and depends on pending counts/lists draining. Abort/reset cannot cancel firmware-owned commands, so error recovery relies on eventual interrupts. Several resource unwind paths must match I/O-vs-memory BAR mode and coherent DMA allocations.

## Test/Build Signals
Build signals include successful compilation with `megaraid.h`, SCSI core, PCI, optional procfs, and optional stats/clustering flags. Runtime validation includes PCI probe on supported IDs, mailbox setup, adapter inquiry, SCB pool initialization, logical and physical channel scanning, successful read/write/inquiry passthrough, interrupt completion for both BAR modes, procfs files producing sane output, privileged ioctl query/command behavior, abort/reset handling, logical-drive delete quiescence, and cache flush during remove/shutdown.
