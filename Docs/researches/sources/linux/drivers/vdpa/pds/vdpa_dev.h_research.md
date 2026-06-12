# Research: sources/linux/drivers/vdpa/pds/vdpa_dev.h

## Purpose
This header defines the private PDS vDPA device and virtqueue state shared by the command, debugfs, auxiliary, and vDPA operation files.

## Important APIs/Data Structures
`struct pds_vdpa_vq_info` stores readiness, descriptor/available/used addresses, queue length, queue id, IRQ number/name, notification pointer and physical address, doorbell value, avail/used indices, event callback, and back pointer to the device. `struct pds_vdpa_device` embeds `struct vdpa_device`, references `pds_vdpa_aux`, contains a fixed VQ array, feature state, vDPA index, queue count, selected MAC, config callback, and notifier block. Constants include `PDS_VDPA_MAX_QUEUES`, `PDS_VDPA_MAX_QLEN`, and `PDS_VDPA_PACKED_INVERT_IDX`.

## Control Flow
The header itself has no runtime flow. `vdpa_dev.c` initializes and mutates these structures during add, status changes, queue setup/reset, feature negotiation, event handling, and deletion. `cmds.c` consumes `pds_vdpa_vq_info` when sending queue commands. `debugfs.c` reads the same state for diagnostics.

## Dependencies
It includes PCI and vDPA kernel headers and relies on Ethernet address length definitions through transitive includes in users. It forward-references `struct pds_vdpa_aux`.

## Integration Points
This is the main private ABI inside the PDS vDPA module. It connects vDPA callbacks, adminq command payloads, IRQ handlers, PDS notifier callbacks, and debugfs views around a shared queue/device representation.

## Risks
The fixed `PDS_VDPA_MAX_QUEUES` array must cover firmware-reported queues; `pds_vdpa_get_mgmt_info` caps management max queues accordingly. Queue indices and IRQ indices are directly tied, so mismatches can break callbacks. Packed-ring inversion is represented as a shared constant and must stay consistent across state conversion and command submission.

## Test/Build Signals
Compile success validates all shared fields used by module components. Runtime validation comes from debugfs `vqNN` files, successful queue init/reset adminq commands, and correct IRQ callback delivery.
