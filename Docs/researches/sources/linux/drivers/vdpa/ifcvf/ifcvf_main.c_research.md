# Research: sources/linux/drivers/vdpa/ifcvf/ifcvf_main.c

## Purpose
`ifcvf_main.c` is the PCI and vDPA integration layer for Intel IFC VF hardware. It registers a PCI driver, exposes a vDPA management device, creates/removes vDPA devices on request, implements `vdpa_config_ops`, and manages interrupt allocation modes.

## Important APIs/data structures
The file uses `struct ifcvf_vdpa_mgmt_dev` for the management device, `struct ifcvf_adapter` for each vDPA device, and `struct ifcvf_hw` for shared hardware state. `ifc_vdpa_ops` implements feature negotiation, status/reset, queue state/address/ready/callback/kick, config access, IRQ reporting, generation, notification area, and queue grouping. `ifcvf_vdpa_mgmt_dev_ops` exposes `dev_add` and `dev_del`.

## Control flow
PCI probe enables the device, maps BARs 0, 2, and 4, sets a 64-bit DMA mask, allocates the management wrapper, initializes `ifcvf_hw`, reads hardware features and config size, selects net or block management ID tables, and registers the vDPA management device. `dev_add` allocates an adapter, applies optional provisioned feature masks, names and registers the vDPA device. `set_status()` requests IRQs on the first `DRIVER_OK` transition; reset stops callbacks, frees IRQs if needed, and resets the hardware. IRQ request logic tries per-VQ plus config vectors, falls back to shared VQ/config layouts depending on allocated MSI-X count, and wires callbacks to vDPA clients.

## Dependencies
The file depends on PCI managed resource APIs, MSI-X, vDPA core and management-device APIs, virtio net/block IDs, sysfs/module infrastructure, and the low-level helpers declared in `ifcvf_base.h`.

## Integration points
The PCI ID table matches Intel IFC VF network and block devices using Red Hat/Qumranet virtio transitional IDs and Intel subsystem IDs. vDPA userspace creates devices through the registered management device; vDPA core calls `ifc_vdpa_ops`; hardware access is delegated to `ifcvf_base.c`.

## Risks
The `dev_add` path returns `-EINVAL` for unsupported provisioned features without releasing the just-allocated adapter in that branch, so error handling around early returns deserves attention. IRQ mode fallback is complex: per-VQ IRQ reporting returns `-EINVAL` when VQs share a vector, and config IRQ free logic must match allocation mode. `set_status()` cannot report IRQ allocation failure directly because the status setter returns void. The driver intentionally does not implement map operations because hardware lacks on-chip IOMMU support.

## Test/build signals
Build signals include successful module build and PCI device table emission. Runtime signals include PCI probe, BAR mapping, management-device registration, vDPA device add/delete, feature mask provisioning, queue notification area reporting, IRQ allocation on `DRIVER_OK`, vq/config callbacks firing, and clean remove freeing vring and management structures.
