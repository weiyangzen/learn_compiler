# Research: sources/linux/drivers/scsi/storvsc_drv.c

## Purpose
`storvsc_drv.c` is the Hyper-V virtual storage SCSI driver. It implements the VM storage wire protocol over VMBus, negotiates protocol and channel properties with the host, maps Linux SCSI commands to Hyper-V SRB packets, supports multi-channel I/O distribution, handles hot-add/hot-remove notifications, and exposes SCSI/IDE/Fibre Channel synthetic storage devices to the Linux SCSI midlayer.

## Important APIs/Data Structures
Protocol structures include `struct vstor_packet`, `struct vmscsi_request`, `struct vmstorage_protocol_version`, `struct vmstorage_channel_properties`, and `struct hv_fc_wwn_packet`. Runtime state is split between `struct storvsc_device` for VMBus/device state and `struct hv_host_device` for SCSI host-private state. Per-command state is `struct storvsc_cmd_request`, stored via `scsi_host_template.cmd_size`.

The SCSI host template `scsi_driver` provides queueing, host reset, timeout, device init/configure, geometry, and queue-depth hooks. VMBus integration is through `id_table`, `storvsc_drv`, `storvsc_probe`, `storvsc_remove`, suspend/resume callbacks, `vmbus_open`, `vmbus_sendpacket`, `vmbus_sendpacket_mpb_desc`, and callback `storvsc_on_channel_callback`.

## Control Flow
Module init computes aligned ring size and max outstanding requests per channel, optionally attaches FC transport, then registers the VMBus driver. Probe sizes `can_queue`, allocates the SCSI host and `storvsc_device`, connects to the VSP, configures max LUN/target/channel counts by device GUID, computes max transfer and SG limits, creates an ordered error workqueue, adds the host, scans SCSI/FC hosts, or adds a fixed IDE target.

Connection starts by opening the VMBus channel and running `storvsc_channel_init`: begin initialization, try protocol versions from newest to oldest, query channel properties, allocate the per-CPU channel array, optionally request FC WWN data, end initialization, and request subchannels when supported. Queueing builds an SRB from `scsi_cmnd`, maps SG lists into Hyper-V PFN arrays, chooses a channel using CPU/NUMA/ring-availability heuristics, sends an in-band or multipage-buffer packet, and increments outstanding I/O.

Receive callbacks parse VMBus packets by transaction ID. Init/reset packets complete waiters; command completions locate `scsi_cmnd` by tag, unmap DMA, copy status/sense, compute residuals, schedule rescan/remove work for relevant errors, call `scsi_done`, and drain outstanding counts. Unsolicited enumerate/remove messages queue host scan work.

## Dependencies
The file depends on the Hyper-V VMBus API, Hyper-V page/PFN helpers, Linux SCSI midlayer, optional FC transport attributes, block queue timeouts, DMA mapping, CPU masks, NUMA helpers, workqueues, completions, and module parameters. Its wire constants must match Hyper-V host protocol expectations.

## Integration Points
VMBus GUIDs bind synthetic SCSI, IDE, and FC devices. SCSI midlayer integration is through `scsi_host_template`; FC integration publishes host/node names and remote ports when `CONFIG_SCSI_FC_ATTRS` is enabled. Hotplug and error recovery integrate with SCSI scans/removals via `handle_error_wq`. Multi-channel integration uses VMBus subchannel creation callbacks and target CPU change callbacks.

## Risks
Packet validation is critical because VMBus messages can be unsolicited and transaction ID zero has special meaning. The channel array is sparsely populated and concurrently updated, so `READ_ONCE`, `WRITE_ONCE`, and `stor_device->lock` ordering matter. Queueing must free large PFN payload allocations on every failure path and unmap DMA exactly once. `vmstor_proto_version` is global, so mixed host/device assumptions need care. Host error behavior is partly worked around in code; changing command filtering can expose Hyper-V protocol quirks.

## Test/Build Signals
Build signals include `CONFIG_HYPERV`, VMBus, SCSI, DMA mapping, and optional `CONFIG_SCSI_FC_ATTRS`. Runtime validation should show successful VMBus registration, protocol negotiation, channel open, SCSI host scan, normal read/write completions with correct residuals, host reset completion, hot-add/hot-remove workqueue behavior, suspend/resume reconnect, FC WWN publication, and multi-channel subchannel creation on multi-vCPU systems.
