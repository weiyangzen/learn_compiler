# Research: sources/linux/drivers/scsi/megaraid/megaraid_mbox.c

## Purpose

`megaraid_mbox.c` implements the LSI Logic MegaRAID mailbox low-level SCSI driver. It binds supported PCI controllers to the Linux SCSI mid-layer, allocates DMA-backed mailbox command resources, translates SCSI commands into MegaRAID firmware mailbox or passthrough commands, handles interrupts and deferred completions, integrates with the common management module, and exposes small sysfs helpers for management applications and logical-drive mapping.

## Important APIs/Data Structures

- Module parameters control behavior: `unconf_disks`, `busy_wait`, `max_sectors`, `cmd_per_lun`, `fast_load`, and `debug_level`.
- `pci_id_table_g` lists supported mailbox-generation controllers and feeds `MODULE_DEVICE_TABLE`.
- `megaraid_pci_driver` wires PCI probe, remove, and shutdown to `megaraid_probe_one`, `megaraid_detach_one`, and `megaraid_mbox_shutdown`.
- `megaraid_template_g` is the `scsi_host_template`; important hooks are queuecommand, abort, host reset, queue-depth changes, and sysfs attribute groups.
- `adapter_t` from `mega_common.h` is the generic per-controller state; `mraid_device_t` from `megaraid_mbox.h` is the mailbox-specific state accessed through `ADAP2RAIDDEV`.
- `scb_t` is the generic command block; each SCB points at an `mbox_ccb_t` containing mailbox, passthrough, extended passthrough, and scatter-gather DMA resources.
- Firmware-facing structures from `mbox_defs.h` drive command construction: `mbox_t`, `mbox64_t`, `mraid_passthru_t`, `mraid_epassthru_t`, and inquiry/product structures.
- Management integration uses `mraid_mmadp_t`, `uioc_t`, `mraid_mm_register_adp`, `mraid_mm_unregister_adp`, and `mraid_mm_adapter_app_handle`.

## Control Flow

Driver lifecycle:

1. `megaraid_init` validates module parameters and registers the PCI driver.
2. `megaraid_probe_one` enables the PCI device, sets bus mastering and a 32-bit DMA mask, allocates `adapter_t`, initializes queues and locks, initializes mailbox hardware state, registers with the common management module, stores PCI driver data, and attaches a SCSI host.
3. `megaraid_init_mbox` allocates `mraid_device_t`, requests PCI regions, maps controller memory, allocates command packets and DMA pools, fires a firmware sync command, requests the IRQ, queries product/firmware data, probes extended CDB, clustering, random-delete, max SG, and channel classes, allocates sysfs resources, optionally enables a 64-bit DMA mask, and initializes the completion tasklet.
4. `megaraid_io_attach` allocates a SCSI host, stores the adapter in hostdata, fills queue limits/topology, adds the host, and starts SCSI scanning.
5. Remove and shutdown paths stop SCSI I/O, unregister management, flush caches, kill the tasklet, free DMA resources, release IRQ/MMIO/PCI regions, and drop references.

SCSI I/O flow:

1. `megaraid_queue_command_lck` calls `megaraid_mbox_build_cmd`.
2. `megaraid_mbox_build_cmd` maps Linux SCSI channel/target/LUN to MegaRAID logical or physical addressing. Some commands complete locally, such as non-cluster `TEST_UNIT_READY` and logical-drive `MODE_SENSE`.
3. Logical read/write CDBs become `MBOXCMD_LREAD64` or `MBOXCMD_LWRITE64` with parsed LBA/sector counts and a firmware SG list.
4. Logical inquiry/read-capacity and physical device commands become passthrough or extended passthrough commands.
5. `megaraid_mbox_runpendq` queues the SCB, then drains the pending list while the adapter is not quiescent.
6. `mbox_post_cmd` waits briefly for the shared mailbox, copies the per-command mailbox into the shared mailbox, assigns the command ID, increments outstanding command count, and rings the inbound doorbell.

Completion and recovery:

1. `megaraid_isr` calls `megaraid_ack_sequence`, which verifies the outbound doorbell signature, copies completed command IDs, decrements outstanding commands, finds kernel or management SCBs, records firmware status, acknowledges the interrupt, and schedules the tasklet.
2. `megaraid_mbox_dpc` drains the completed list, handles management SCBs separately, converts firmware statuses to Linux SCSI results, copies request sense for passthrough failures, unmaps DMA, frees SCBs, and calls `scsi_done`.
3. `megaraid_abort_handler` can complete commands still on the pending or completed lists, but it cannot abort firmware-owned commands and returns failure for those.
4. `megaraid_reset_handler` drains pending commands, waits up to the configured reset window for firmware-owned commands to finish, marks hardware error if they do not, and resets cluster reservations when high availability is enabled.

Internal firmware command flow:

1. `mbox_post_sync_cmd` and `mbox_post_sync_cmd_fast` issue blocking mailbox commands without the normal interrupt-driven SCB path.
2. Helper probes query product info, extended CDB support, high availability initiator ID, random-delete support, maximum SG elements, channel class, and cache flush.
3. `megaraid_mbox_setup_device_map` maps logical drives to the virtual SCSI channel and physical devices to their real channels.

Management/sysfs flow:

1. `megaraid_cmm_register` allocates user SCBs, initializes management CCBs, and registers a `mraid_mmadp_t` with the common management module.
2. `megaraid_mbox_mm_handler` handles `GET_ADAP_INFO` directly or forwards `MBOX_CMD` to `megaraid_mbox_mm_command`.
3. Management mailbox commands use SCB IDs offset by `MBOX_MAX_SCSI_CMDS`; completions call `megaraid_mbox_mm_done`, which returns the SCB to the user pool and invokes `kioc->done`.
4. Random logical-drive deletion first quiesces new firmware submissions and waits for outstanding commands to drain.
5. Sysfs logical-drive attributes use a management command plus timer/waitqueue to fetch the current LDID map.

## Dependencies

- Includes and depends on `megaraid_mbox.h`, which pulls in `mega_common.h`, `mbox_defs.h`, and `megaraid_ioctl.h`.
- Requires the common management module symbols exported by `megaraid_mm.c`.
- Uses Linux PCI, DMA pool/coherent allocation, SCSI host/mid-layer, scatterlist DMA mapping, tasklet, IRQ, timer, waitqueue, mutex, and sysfs APIs.
- Depends on mailbox firmware doorbell semantics and magic interrupt signature `0x10001234`.
- Build inclusion is controlled by `CONFIG_MEGARAID_MAILBOX`, which depends on `CONFIG_MEGARAID_MM`.

## Integration Points

- PCI core integration: hotplug probe/remove/shutdown via `struct pci_driver`.
- SCSI mid-layer integration: host template, `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, queuecommand, abort, reset, and completion callbacks.
- DMA subsystem integration: coherent shared mailbox, command pools, passthrough pools, and SG pools.
- Firmware integration: synchronous and asynchronous mailbox command posting through memory-mapped inbound/outbound doorbells.
- Management module integration: adapter registration, `uioc_t` dispatch, management command completion, and app handle lookup.
- Sysfs integration: host-level app handle and device-level logical-drive mapping attributes.

## Risks

- The shared mailbox is a single hardware-owned structure protected by `mailbox_lock`; any missed memory barrier or lock misuse can corrupt command posting or completion.
- `adapter->outstanding_cmds` is updated in interrupt and queueing paths but is not an atomic type; correctness depends on surrounding lock/context assumptions.
- `adapter->quiescent` is incremented/decremented for logical-drive deletion and tested in pending-queue draining; imbalance can permanently stall I/O or allow unsafe delete operations.
- Error unwinding in probe is complex and spans PCI regions, MMIO, IRQ, tasklet, DMA pools, management registration, and SCSI host references.
- The abort path cannot cancel firmware-owned commands, so reset handling is the real recovery mechanism for hung firmware.
- Sysfs `get_ldmap` reuses one UI command and DMA buffer under a mutex; timeout completion racing with late firmware completion must preserve `uioc_t` lifetime.
- Management command IDs share the firmware completion namespace with SCSI command IDs by offset; completion bounds mistakes can corrupt the wrong SCB pool.
- Physical disk exposure depends on inquiry data and drive state. The `unconf_disks` parameter changes data-migration visibility and must not expose active RAID members.
- Several functions rely on firmware returning valid status bytes; timeout paths include `BUG()` or hardware-offline behavior, so malformed firmware responses are high impact.

## Test/Build Signals

- Build signals: `CONFIG_MEGARAID_MAILBOX` with `CONFIG_MEGARAID_MM` should compile and link exported management symbols; warnings around DMA casts, packed structs, and callback signatures are significant.
- Probe signals: supported PCI device logs, successful MMIO map, IRQ registration, firmware sync, product info query, SCSI host creation, and host scan.
- I/O signals: logical drive `READ_6/10/12`, `WRITE_6/10/12`, inquiry/read-capacity passthrough, physical passthrough, and extended CDB commands complete with correct SCSI results.
- Management signals: `/dev/megadev0` old ioctl mailbox commands reach `megaraid_mbox_mm_handler`, complete through `megaraid_mbox_mm_done`, and copy status back to userspace.
- Sysfs signals: `megaraid_mbox_app_hndl` returns a nonzero app handle for registered adapters; `megaraid_mbox_ld` reports logical-drive mapping when random deletion is supported.
- Recovery signals: pending-list abort succeeds, firmware-owned abort returns failure, reset drains outstanding commands or marks hardware error, and shutdown flushes adapter/disk caches.
