# Research: sources/linux/drivers/s390/crypto/vfio_ap_private.h

## Purpose

This header defines the private shared data model for the VFIO AP matrix driver. It is the contract between the module setup code and the mediated-device operations code for matrix devices, mdev state, AP queue objects, and the small set of cross-file functions.

## Important APIs/Data Structures

`struct ap_matrix_dev` represents the singleton matrix device. It stores the Linux device, host AP configuration information, the mdev list, coarse mdev and guest locks, the AP driver pointer, and mdev parent/type metadata.

`struct ap_matrix` stores adapter, usage-domain, and control-domain masks with maximum IDs. `struct ap_queue_table` wraps a hashtable of queue objects. `struct ap_matrix_mdev` embeds a `struct vfio_device`, assigned and shadow matrices, KVM and PQAP hook state, eventfd triggers, queue table, and deferred AP config addition masks. `struct vfio_ap_queue` stores the queue's APQN, owning mdev, saved AQIC resources, reset list node, reset status, and reset work.

## Control Flow

The header itself has no executable control flow. It shapes the control flow in `vfio_ap_drv.c` and `vfio_ap_ops.c`: the module creates `matrix_dev`, AP queue probe creates `vfio_ap_queue` objects, mdev probe creates `ap_matrix_mdev` objects, and queue/mdev linking is represented through `matrix_mdev` pointers plus queue hash membership.

## Dependencies

The header depends on Linux mdev, eventfd, mutex, KVM host, VFIO, hashtable, and AP bus declarations. It includes `ap_bus.h` for AP configuration, AP device, and AP queue related types and constants.

## Integration Points

It declares `matrix_dev` for the global singleton and function prototypes for mdev registration, queue probe/remove, resource-in-use checks, and AP configuration notifications. These declarations are used by the AP driver setup in `vfio_ap_drv.c` and implemented in `vfio_ap_ops.c`.

## Risks

The structures encode ownership and lifetime relationships but cannot enforce locking. `matrix_mdev->kvm`, `vfio_ap_queue->matrix_mdev`, eventfd contexts, and pinned IOVA state all require disciplined cleanup in implementation code. Mask sizes are fixed to AP architectural maxima, so code copying or filtering them must use the correct `AP_DEVICES` or `AP_DOMAINS` width.

## Test/Build Signals

Build validates that included subsystems provide all referenced types. Runtime signals are indirect: correct mdev creation, AP queue probe/remove, queue reset, KVM attach/detach, and config-change behavior all depend on these structures staying layout-compatible with their users.
