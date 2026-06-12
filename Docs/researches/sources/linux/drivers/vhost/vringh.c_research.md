# Research: sources/linux/drivers/vhost/vringh.c

## Purpose
This file implements host-side helpers for consuming and producing virtio split-ring descriptors from userspace memory, kernel memory, or memory translated by vhost IOTLB. It exports the `vringh_*` API used by drivers that need generic descriptor walking, iov construction, used-ring completion, and notification decisions.

## Important APIs and Data Structures
Important exported APIs include `vringh_init_user`, `vringh_getdesc_user`, `vringh_iov_pull_user`, `vringh_iov_push_user`, `vringh_complete_user`, `vringh_complete_multi_user`, `vringh_notify_enable_user`, `vringh_notify_disable_user`, and `vringh_need_notify_user`. Kernel equivalents are `vringh_init_kern`, `vringh_getdesc_kern`, `vringh_complete_kern`, notify helpers, and IOTLB variants such as `vringh_init_iotlb`, `vringh_set_iotlb`, `vringh_getdesc_iotlb`, `vringh_iov_pull_iotlb`, and `vringh_complete_iotlb`.

Core internal helpers are `__vringh_get_head`, `__vringh_iov`, `__vringh_complete`, `__vringh_need_notify`, and `vringh_iov_xfer`. `struct vringh_kiov`/`struct vringh_iov` hold readable and writable scatter-gather views, while `struct iotlb_vec` batches translated IOV or bio_vec entries.

## Control Flow
Initialization validates a power-of-two queue size, records feature-derived endian/event-index flags, and stores ring pointers. Descriptor processing reads `avail->idx`, applies a read barrier, loads the next head, walks direct and indirect descriptor chains, checks for loops and read-after-write ordering, grows iov arrays as needed, and returns readable/writable iovs. Completion writes used entries with wrap handling, applies a write barrier, updates `used->idx`, then `need_notify` decides whether the peer must be interrupted. IOTLB paths translate guest addresses under `iotlb_lock` before copying.

## Dependencies
The file depends on virtio ring definitions, user access helpers, kernel slab allocation, exported symbols, ratelimited logging, and conditionally `CONFIG_VHOST_IOTLB` for `vhost_iotlb`, `bio_vec`, and highmem mapping.

## Integration Points
It is a reusable ring engine beneath virtio/vhost-style drivers. Userspace rings call into user accessors and caller-provided range validators; kernel rings use direct memory access; IOTLB rings integrate with vhost memory maps and permission bits `VHOST_MAP_RO`/`VHOST_MAP_WO`.

## Risks
Descriptor chains are attacker-controlled in many uses. Risks include invalid ring sizes, wrapped addresses, multilevel indirect descriptors, descriptor loops, missing range validation, short user copies, stale IOTLB mappings, and notification races. The barrier pairs around avail and used indices are correctness-critical.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_VHOST_IOTLB`. Runtime tests should cover empty rings, direct and indirect descriptors, malformed loops, user-copy faults, event-index notification behavior, iov resizing, IOTLB permission failures, and used-ring wraparound.
