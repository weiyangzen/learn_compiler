# Research: sources/linux/drivers/usb/storage/scsiglue.c

## Purpose
`scsiglue.c` connects usb-storage devices to the Linux SCSI midlayer. It defines the default `scsi_host_template`, configures device quirks and queue limits, enqueues commands to the usb-storage control thread, handles abort/reset callbacks, and exposes proc/sysfs reporting.

## Important APIs/Data Structures
- `usb_stor_host_template` is the base SCSI host template copied into per-driver templates by `usb_stor_host_template_init()`.
- `sdev_init()` sets default inquiry length, forced LUN scanning for multi-LUN Bulk devices, and skip flags.
- `sdev_configure()` adjusts queue limits and many SCSI device flags based on usb-storage flags, device type, vendor IDs, and protocol.
- `queuecommand_lck()` is the SCSI queue entry point; it sets `us->srb`, completes `us->cmnd_ready`, or fails commands during disconnect and invalid ATA passthrough.
- `command_abort_matching()`, `command_abort()`, `device_reset()`, and `bus_reset()` implement SCSI error handling callbacks.
- `usb_stor_sense_invalidCDB` is an exported fixed sense buffer for invalid CDB handling.

## Control Flow
- During host setup, a subdriver calls `usb_stor_host_template_init()`, which copies the default template and replaces the name, proc name, and module owner.
- As SCSI devices are discovered, `sdev_init()`, `target_alloc()`, and `sdev_configure()` set midlayer behavior to avoid common USB-storage device failures.
- When a command is queued, `queuecommand_lck()` verifies no other command is active, checks disconnect state and ATA passthrough quirks, stores the command in `us->srb`, and wakes the usb-storage control thread.
- Abort and reset paths mark timeout/reset flags, stop the active transport if needed, wait for completion, and invoke either the transport reset or USB port reset.
- Proc and sysfs handlers expose device identity, protocol/transport names, quirks, and a writable `max_sectors` attribute.

## Dependencies
- Uses Linux SCSI midlayer APIs, block queue limit APIs, DMA mapping limit APIs, and USB-storage state from `struct us_data`.
- Calls usb-storage transport control helpers such as `usb_stor_stop_transport()` and `usb_stor_port_reset()`.
- Uses flags and constants shared with the usb-storage core and protocol layer.

## Integration Points
- Every usb-storage subdriver in this subset declares a `struct scsi_host_template` and passes it to usb-storage probe; this file provides the canonical initialization routine.
- The SCSI queue path hands commands to the usb-storage core thread through `us->cmnd_ready`.
- Exported reset reporting functions let lower-level transport code notify the SCSI layer about device or bus resets.
- The exported invalid-CDB sense buffer is used by queue-time ATA passthrough filtering.

## Risks
- Many compatibility flags are broad heuristics; changing them can affect large classes of USB disks, card readers, cameras, and phones.
- Command queueing assumes one active command through `us->srb`; races are guarded by host locks and flags but remain central to correctness.
- Queue-limit changes must respect DMA mapping maximums or block-layer submissions can fail in constrained DMA environments.
- The sysfs `max_sectors` store path directly changes queue limits and must validate user input carefully.

## Test/Build Signals
- Build signals include successful `scsi_host_template` initialization and exported GPL symbols matching `scsiglue.h`.
- Runtime signals include proc output for protocol/transport/quirks, sysfs `max_sectors`, and debug logs from abort/reset paths.
- Tests should cover device discovery for disk and non-disk types, command queueing during normal operation and disconnect, invalid ATA CDB rejection, abort handling, device reset, bus reset, and queue-limit updates.
