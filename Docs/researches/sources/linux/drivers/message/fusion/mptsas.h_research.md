# Research: sources/linux/drivers/message/fusion/mptsas.h

## Purpose

This header defines the SAS-specific private data structures used by the Fusion MPT SAS host driver. It does not implement behavior; instead it describes how `mptsas.c` represents firmware events, hotplug actions, OS-to-firmware device mappings, SAS topology, PHY/port/rphy linkage, and enclosure metadata.

## Important APIs/Data Structures

- `struct mptsas_target_reset_event` records a queued SAS target-reset event, the original `EVENT_DATA_SAS_DEVICE_STATUS_CHANGE`, whether reset has been issued, and timing state.
- `enum mptsas_hotplug_action` classifies hotplug work into device, RAID volume, physical disk, physical disk reprobe, inactive-volume, delete, and ignore actions.
- `struct mptsas_mapping` stores an `(id, channel)` pair. `struct mptsas_device_info` stores both OS and firmware mappings plus SAS address, device-info flags, enclosure slot, enclosure logical ID, logical-volume and hidden-RAID-component markers, volume ownership, and cached-removal state.
- `struct mptsas_hotplug_event` is the normalized payload passed to hotplug processing. It carries the adapter, action, SAS address, channel/id, device-info flags, firmware handle, PHY ID, physical-disk number, and optional `scsi_device`.
- `struct fw_event_work` wraps firmware event delayed work with list linkage, a user count, adapter pointer, event code, retry counter, and aligned variable-length event payload.
- `struct mptsas_discovery_event` is a simple work item for adapter-level SAS discovery.
- `struct mptsas_devinfo`, `struct mptsas_portinfo_details`, `struct mptsas_phyinfo`, `struct mptsas_portinfo`, and `struct mptsas_enclosure` model the SAS topology and transport-class object links.

## Control Flow

- Firmware event processing allocates `struct fw_event_work`, queues it on the adapter event list, and later decodes `event_data` into typed MPI event payloads in `mptsas.c`.
- Device status and RAID event paths translate raw firmware details into `struct mptsas_hotplug_event`, then dispatch by `enum mptsas_hotplug_action`.
- Discovery and refresh paths fill `struct mptsas_devinfo` from SAS Device/PHY/Expander config pages, attach it to `struct mptsas_phyinfo`, and group PHYs through `struct mptsas_portinfo_details`.
- SCSI target/device callbacks use `struct mptsas_device_info` to preserve the mapping between firmware bus/target IDs and OS-visible SCSI target IDs, especially when RAID volumes and hidden physical disks are involved.
- Transport registration stores Linux `sas_phy`, `sas_port`, `sas_rphy`, and `scsi_target` pointers in the topology structures so later link, enclosure, bay, delete, and reprobe paths can find the right object.

## Dependencies

- The header assumes Linux kernel list/workqueue types such as `struct list_head`, `struct work_struct`, and `struct delayed_work`.
- It depends on Fusion MPT and MPI SAS event/config types such as `MPT_ADAPTER`, `EVENT_DATA_SAS_DEVICE_STATUS_CHANGE`, and the SAS device-info bit definitions consumed by `mptsas.c`.
- It depends on Linux SCSI/SAS transport declarations for `struct scsi_device`, `struct scsi_target`, `struct sas_phy`, `struct sas_port`, and `struct sas_rphy`.

## Integration Points

- Included by `mptsas.c` as the SAS driver's private contract.
- `struct mptsas_device_info` bridges firmware config pages, SCSI target allocation, hidden RAID component handling, and queue-full event remapping.
- `struct mptsas_phyinfo` and `struct mptsas_portinfo_details` bridge firmware topology records to Linux SAS transport objects.
- `struct fw_event_work` is the handoff format between the MPT event callback and the delayed-work event processor.

## Risks

- Several structures store raw pointers to transport objects whose lifetime is owned by the SCSI/SAS core. Delete paths must clear those pointers consistently to avoid stale references.
- The firmware-to-OS mapping state can become stale across hotplug, reset, or RAID reprobe events; the `is_cached` marker exists to preserve removed-device information but also creates a risk of using old mappings.
- `struct fw_event_work` has a flexible array payload and a manual user count, so allocation size, event payload alignment, and cancellation paths must stay consistent.
- The topology structures assume a 64-bit `phy_bitmask` and carry a comment about extending support beyond 255 PHYs, so very large topologies may not fit intended future requirements.
- This header is private and tightly coupled to `mptsas.c`; changing fields affects many event, discovery, and teardown paths at once.

## Test/Build Signals

- Build signal: this header must compile wherever `mptsas.c` includes it after the Fusion MPT, SCSI, and SAS transport declarations are available.
- Runtime signal: correct population of these structures is reflected by SAS transport sysfs objects, stable OS-to-firmware target mapping, and correct RAID hidden-disk visibility.
- Hotplug signal: add/delete/reprobe actions should update `mptsas_device_info` and topology structures without leaking stale `sas_rphy`, `sas_port`, or `scsi_target` references.
