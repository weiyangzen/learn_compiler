# Research: sources/linux/drivers/s390/crypto/vfio_ap_ops.c

## Purpose

This file implements the VFIO AP mediated-device operations and AP queue management. It lets userspace assign AP adapters, domains, and control domains to mediated devices, exposes the resulting matrix to KVM guests, handles guest PQAP(AQIC) interception for AP interrupt control, resets queues during ownership changes, and reacts to host AP configuration changes.

## Important APIs/Data Structures

The key runtime objects are `struct ap_matrix_mdev`, `struct vfio_ap_queue`, `struct ap_matrix`, and the global `matrix_dev`. Mdev state tracks assigned masks, shadow guest APCB masks, a KVM pointer, a PQAP hook, eventfd triggers, queue hash table, and deferred host-configuration additions. Queue state tracks APQN, owning mdev, pinned NIB IOVA, saved ISC, reset status, and reset work.

Public functions exported through `vfio_ap_private.h` are `vfio_ap_mdev_register()`, `vfio_ap_mdev_unregister()`, `vfio_ap_mdev_probe_queue()`, `vfio_ap_mdev_remove_queue()`, `vfio_ap_mdev_resource_in_use()`, `vfio_ap_on_cfg_changed()`, and `vfio_ap_on_scan_complete()`.

## Control Flow

Mdev creation allocates a VFIO device, initializes matrices and queue hash state, registers the emulated IOMMU device, and links the mdev into `matrix_dev->mdev_list`. Sysfs store handlers assign or unassign adapters, domains, and control domains, validating against host-owned zcrypt resources and other mdevs. Assignment updates the mdev matrix, links matching queue objects, filters unavailable APQNs into the shadow APCB, updates the guest through `kvm_arch_crypto_set_masks()`, and resets filtered queues.

When a VFIO device opens, `vfio_ap_mdev_set_kvm()` installs the PQAP hook and updates the guest APCB. `handle_pqap()` services guest AQIC requests, enabling interrupts by validating and pinning the NIB, registering the guest ISC, and issuing `ap_aqic()`, or disabling interrupts and freeing saved resources. Queue removal and mdev close reset queues and unpin/unregister interrupt resources. Host AP config callbacks hot-unplug removed resources and defer hot-plug of added resources until scan completion.

## Dependencies

This file depends on VFIO and mdev APIs, KVM s390 crypto hooks and GISA/GISC helpers, AP bus instructions such as TAPQ, AQIC, ZAPQ, and AP test queue, bitmap helpers using inverse AP bit numbering, eventfd, UUID formatting, and the debug macros in `vfio_ap_debug.h`.

## Integration Points

The AP driver in `vfio_ap_drv.c` calls queue probe/remove and config callbacks. KVM calls the installed PQAP hook for AQIC interception. Userspace interacts through mdev sysfs attributes, VFIO device ioctls, request/config-change eventfds, and queue `status` sysfs attributes.

## Risks

Lock ordering is critical: guests lock, optional KVM lock, then mdevs lock. AQIC paths pin guest memory and register GISC state, so every failure or reset path must unpin and unregister correctly. The matrix model cannot pass or remove a single APQN without affecting an adapter/domain cross product, so filtering and reset logic can surprise users. Host config callbacks dereference `matrix_mdev->kvm` in some paths and assume attached guests. Bitmap width mismatches around AP devices versus domains are high-risk maintenance points.

## Test/Build Signals

Build requires VFIO, mdev, KVM s390, AP bus, and s390 UV helpers for secure NIB validation. Runtime tests should cover mdev create/remove, assigning and unassigning adapters/domains/control domains, `ap_config` bulk updates, duplicate APQN sharing rejection, zcrypt-owned resource rejection, VFIO info and IRQ ioctls, request and config-change eventfds, PQAP AQIC enable/disable, queue removal while assigned, host AP config add/remove, and reset completion behavior.
