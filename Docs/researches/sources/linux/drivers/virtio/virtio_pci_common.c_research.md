# Research: sources/linux/drivers/virtio/virtio_pci_common.c

## Purpose
This file provides the shared virtio PCI transport implementation used by both legacy and modern virtio PCI frontends. It owns PCI probing/removal, interrupt allocation and dispatch, common virtqueue bookkeeping, PM/reset hooks, SR-IOV enablement, and fallback selection between modern and legacy transports.

## Important APIs and Data Structures
The file operates on `struct virtio_pci_device` and `struct virtio_pci_vq_info` from `virtio_pci_common.h`. Public common helpers include `vp_is_avq()`, `vp_synchronize_vectors()`, `vp_notify()`, `vp_del_vqs()`, `vp_find_vqs()`, `vp_bus_name()`, `vp_set_vq_affinity()`, `vp_get_vq_affinity()`, and `virtio_pci_vf_get_pf_dev()`. Internally, `vp_find_vqs_msix()` and `vp_find_vqs_intx()` create queues under different interrupt models, while `virtio_pci_probe()` chooses modern or legacy mode.

## Control Flow
PCI probe allocates `struct virtio_pci_device`, enables the PCI function, probes modern first unless `force_legacy` is set, falls back as appropriate, sets bus mastering, and registers the virtio device. Queue discovery first tries MSI-X with per-queue vectors, then MSI-X with slow-path queues sharing the config vector, then MSI-X with one shared queue vector, and finally INTx if an IRQ exists. Each queue is created by the mode-specific `setup_vq` callback, inserted into either the normal or slow-path queue list, and later destroyed by `vp_del_vqs()`. Removal unregisters the virtio device, disables SR-IOV, tears down the selected transport, and disables PCI.

## Dependencies
The file depends on PCI core APIs, virtio core/ring APIs, MSI-X and INTx IRQ handling, CPU affinity masks, PM sleep hooks, PCI reset error handlers, SR-IOV APIs, and the mode-specific legacy/modern probe and queue callbacks.

## Integration Points
Legacy and modern transport files fill `config_vector`, `setup_vq`, `del_vq`, and optionally `avq_index` callbacks on `struct virtio_pci_device`. The generic virtio core reaches this layer through config ops installed by those transport files. SR-IOV management calls `virtio_pci_sriov_configure()`, and VF helper users call `virtio_pci_vf_get_pf_dev()` to find the PF virtio device.

## Risks
Interrupt setup has several fallback paths, so cleanup must free only what was allocated and must clear affinity hints. Slow-path admin queues share the config vector in some policies, which affects callback latency and interrupt routing. `vp_del_vq()` treats reset queues specially to avoid rejoining interrupt lists unexpectedly. Probe fallback behavior changes with `force_legacy`, and legacy mode is optional under `CONFIG_VIRTIO_PCI_LEGACY`. SR-IOV enablement is rejected unless the device is driver-ready and negotiated `VIRTIO_F_SR_IOV`.

## Test and Build Signals
Build signals include successful compilation with and without legacy support, PM sleep, MSI-X, and SR-IOV. Runtime signals include modern/legacy probe fallback messages, functioning queue interrupts under per-queue MSI-X, shared MSI-X, and INTx, correct config-change delivery, affinity hints for per-queue vectors, successful freeze/restore and PCI reset recovery, and expected `-EBUSY`, `-EINVAL`, or `-EPERM` responses from SR-IOV configuration.
