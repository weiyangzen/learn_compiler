# Research: sources/linux/drivers/vdpa/octeon_ep/octep_vdpa_main.c

## Purpose
This file is the PCI and vDPA front end for the Marvell Octeon endpoint vDPA driver. It handles PF/VF probing, SR-IOV setup, VF BAR assignment, management-device registration, vDPA device creation, interrupts, status transitions, and the `vdpa_config_ops` callbacks exposed to the vDPA bus.

## Important APIs/Data Structures
Core private structures are `octep_pf`, `octep_vdpa`, and `octep_vdpa_mgmt_dev`. The `octep_vdpa_ops` table maps vDPA core requests to Octeon hardware helpers. The management table `octep_vdpa_mgmt_dev_ops` provides `dev_add` and `dev_del`. The PCI driver `octep_pci_vdpa` binds Cavium/Marvell PF and VF device IDs.

## Control Flow
PF probe enables PCI, maps the mailbox BAR, reads PF-side configuration, shrinks PF BAR space, and enables SR-IOV on request. SR-IOV enable assigns VF BAR windows and signals VFs with ready signatures. VF probe enables PCI DMA, maps the mailbox BAR, and schedules `octep_vdpa_setup_task`; that worker waits for BAR readiness, maps capabilities, reads hardware features and queues, and registers a vDPA management device. `dev_add` allocates `struct octep_vdpa`, filters provisioned features, verifies mandatory features, names the device, and registers it with `_vdpa_register_device`.

## Dependencies
The driver depends on PCI/SR-IOV, MSI-X interrupts, the vDPA core, virtio PCI common config, DMA mask setup, workqueues, and low-level helpers from `octep_vdpa_hw.c`/`octep_vdpa.h`.

## Integration Points
The vDPA core calls `octep_vdpa_ops` for feature negotiation, status, queue programming, queue state migration, config reads, and notification-area discovery. Device interrupts feed vDPA callbacks by polling per-ring callback notification bytes and the ISR config byte.

## Risks
Setup is asynchronous, so removal must cancel the worker and respect the atomic status state. Interrupt mapping assumes round-robin IRQ-to-ring assignment. PF BAR shrinking/expansion and VF BAR assignment are platform-sensitive. `kick_vq` is unsupported; data-bearing kicks are used instead. Failed IRQ allocation sets device status to FAILED.

## Test/Build Signals
Successful runtime logs include queued setup task, capability mapping, feature reporting, management-device registration, and SR-IOV enablement. Useful failures include BAR initialization timeout, invalid interrupt count, vDPA registration failure, feature verification warnings, and MSI-X request failures.
