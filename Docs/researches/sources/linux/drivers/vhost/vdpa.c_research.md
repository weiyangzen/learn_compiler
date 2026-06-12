# Research: sources/linux/drivers/vhost/vdpa.c

## Purpose
`vdpa.c` implements the vhost-vDPA character-device driver. It binds vDPA devices into `/dev/vhost-vdpa-*` character devices so userspace can drive virtio devices through standard vhost ioctls while the actual data path is handled by vDPA hardware or software backends.

## Important APIs/Data Structures
- `struct vhost_vdpa` owns shared `struct vhost_dev`, the vDPA device pointer, vhost virtqueues, optional IOMMU domain, ASID-to-IOTLB hash buckets, cdev/device state, config eventfd, IOVA range, batch IOTLB state, and suspend state.
- `struct vhost_vdpa_as` associates an ASID with a `struct vhost_iotlb`.
- `VHOST_VDPA_BACKEND_FEATURES` advertises IOTLB message v2, batching, and ASID support; additional backend features are synthesized from vDPA ops.
- `vhost_vdpa_open()` resets the vDPA device, initializes vhost queues with no worker thread, allocates/attaches IOMMU domain when needed, and computes the IOVA range.
- `vhost_vdpa_unlocked_ioctl()` handles vDPA-specific device, config, feature, backend feature, status, suspend/resume, and group/ASID ioctls, then delegates generic vhost/vring ioctls.
- `vhost_vdpa_vring_ioctl()` adapts generic vring state to vDPA `config_ops` calls.
- `vhost_vdpa_process_iotlb_msg()` processes IOTLB update/invalidate/batch messages per ASID.
- `vhost_vdpa_probe()` and `vhost_vdpa_remove()` register/remove per-vDPA cdevs.

## Control Flow
Probe validates that platform-IOMMU mode is only used with one group/AS, allocates `struct vhost_vdpa`, assigns a minor, initializes the embedded device and cdev, allocates the vq array, adds the cdev/device pair, initializes ASID hash buckets, and stores driver data on the vDPA device.

Open enforces single-open with `atomic_cmpxchg`, resets the vDPA device, builds a vq pointer array, assigns `handle_vq_kick` to each queue, calls `vhost_dev_init()` with `use_worker=false` and the vDPA IOTLB handler, allocates an IOMMU domain if the vDPA backend does not provide `set_map` or `dma_map`, records the supported IOVA range, and attaches the object to the file.

Ioctl handling first processes `VHOST_SET_BACKEND_FEATURES` outside the device mutex to validate supported feature combinations. Most other commands run under the vhost device mutex. Device/config commands call vDPA `config_ops`, feature negotiation updates vhost queue feature state, status transitions reset or set the vDPA status and setup/tear down IRQ bypass producers, and vring commands delegate through `vhost_vring_ioctl()` before/after calling vDPA queue ops.

IOTLB writes arrive through `vhost_chr_write_iter()` and dispatch to `vhost_vdpa_process_iotlb_msg()`. Updates create/find an ASID table, validate IOVA range and overlaps, then map either userspace virtual areas (`use_va`) or pinned physical pages. Invalidates unmap and release resources. Batch begin/end defers `set_map()` updates when supported.

Release cleans IRQ bypass, resets the vDPA device, stops vhost queues, unbinds mm, releases config eventfd, unmaps all ASID IOTLBs, frees IOMMU domain and vhost state, clears open state, and completes removal waiters.

## Dependencies
- Shared vhost core for owner, vring, eventfd, IOTLB message parsing, and character write handling.
- vDPA core and `vdpa_config_ops` for device identity, features, status, config space, queue state/address/notification, mapping, suspend/resume, groups, ASIDs, and callbacks.
- IOMMU APIs for platform-IOMMU-backed DMA mapping when the vDPA device does not own mapping.
- MM/GUP APIs for long-term page pinning, shared VMA mapping for VA mode, memlock accounting, and mmap doorbell exposure.
- Character device, device model, IDA minor allocation, irq bypass, and eventfd APIs.

## Integration Points
- Registers a `vdpa_driver` named `vhost_vdpa` and creates `/dev/vhost-vdpa-*` cdevs for matched devices.
- Exposes standard vhost ioctls plus vDPA-specific ioctls such as device ID/status/config, vring enable/group/size, group ASID, IOVA range, config size, vq count, suspend, and resume.
- Uses `vhost_chr_write_iter()` for userspace IOTLB updates and a custom `msg_handler` for vDPA mapping.
- Provides optional `mmap` support for queue notification doorbell pages when vDPA ops expose aligned notification areas.
- Integrates guest notification through eventfd callbacks and optional IRQ bypass producers.

## Risks
- Mapping paths have complex lifetime rules: PA mode pins pages and updates `pinned_vm`, VA mode holds file references, and both must unwind correctly on partial map failures and invalidations.
- Backend feature combinations are constrained; `DESC_ASID` requires `IOTLB_ASID`, persistent maps require backend support, and suspend/resume bits require vDPA ops.
- Vring address/base changes are rejected while the device is running unless suspended; mishandling this can desynchronize hardware queue state.
- Single-open and remove synchronization depend on `opened` and `completion`; release must always complete after cleanup.
- IRQ bypass registration depends on call eventfd lifetime and DRIVER_OK status transitions.
- Devices with vendor-specific mapping ops may need `reset_map()` to restore default state after AS removal.

## Test/Build Signals
- Build coverage requires vhost, vDPA core, character device support, MMU for mmap path, and IOMMU/GUP dependencies for platform mapping.
- Runtime tests need a vDPA device, opening `/dev/vhost-vdpa-*`, setting owner, negotiating features, configuring vrings, setting status through DRIVER_OK, and verifying queue kicks call `kick_vq`.
- IOTLB tests should cover update/invalidate, batch begin/end, ASID errors, IOVA range violations, overlap detection, VA mode, PA mode, and persistent-map reset.
- Device-state tests should cover suspend/resume, reset to status zero, config callbacks, IRQ bypass setup/teardown, mmap notification pages, and removal while the cdev is open.
