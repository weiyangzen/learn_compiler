# Research: sources/linux/virt/kvm/vfio.c

## Purpose

`vfio.c` implements the KVM VFIO bridge pseudo-device. It lets a VM track VFIO files, associate those files with the VM, react to DMA coherency requirements, and optionally attach VFIO IOMMU groups to sPAPR TCE tables.

## Important APIs/Data Structures

- `struct kvm_vfio_file` tracks one VFIO file, plus an optional `iommu_group` under `CONFIG_SPAPR_TCE_IOMMU`.
- `struct kvm_vfio` holds the per-device `file_list`, a mutex, and a `noncoherent` aggregate state.
- VFIO symbol wrappers:
  - `kvm_vfio_file_set_kvm()`
  - `kvm_vfio_file_enforced_coherent()`
  - `kvm_vfio_file_is_valid()`
  - `kvm_vfio_file_iommu_group()` for sPAPR.
- KVM device operations:
  - `kvm_vfio_create()`
  - `kvm_vfio_release()`
  - `kvm_vfio_set_attr()`
  - `kvm_vfio_has_attr()`
- Module-facing functions:
  - `kvm_vfio_ops_init()`
  - `kvm_vfio_ops_exit()`

## Control Flow

`kvm_vfio_ops_init()` registers device ops for `KVM_DEV_TYPE_VFIO`. `KVM_CREATE_DEVICE` later invokes `kvm_vfio_create()`, which enforces one VFIO device per VM, allocates `struct kvm_vfio`, and initializes its list and mutex.

Attribute writes under `KVM_DEV_VFIO_FILE` dispatch to add/delete helpers. Add obtains the userspace fd, validates that it is a VFIO file through dynamically resolved VFIO symbols, rejects duplicates, stores a referenced file, calls `vfio_file_set_kvm(file, kvm)`, and recomputes coherency. Delete finds the matching file, releases any sPAPR group attachment, clears the VFIO file's KVM pointer, drops the file reference, frees the list node, and recomputes coherency.

Coherency recomputation scans all attached files. If any file is not enforced-coherent, the device calls `kvm_arch_register_noncoherent_dma()`. When the aggregate returns to coherent, it calls `kvm_arch_unregister_noncoherent_dma()`.

## Dependencies

- `<linux/vfio.h>` for VFIO exported symbols and file concepts.
- KVM device framework in `kvm_main.c` for registration, create-device ioctl handling, and device file lifetime.
- Architecture hooks `kvm_arch_register_noncoherent_dma()` and `kvm_arch_unregister_noncoherent_dma()`.
- Optional `CONFIG_SPAPR_TCE_IOMMU` dependencies on PowerPC KVM TCE helpers.
- `symbol_get()`/`symbol_put()` allow VFIO integration without static hard binding.

## Integration Points

- `kvm_main.c` calls `kvm_vfio_ops_init()`/`kvm_vfio_ops_exit()` during KVM module lifecycle.
- Userspace manages VFIO files through KVM device attributes.
- VFIO core is notified of the owning VM through `vfio_file_set_kvm`.
- sPAPR TCE support attaches a VFIO IOMMU group to a KVM TCE table when requested.

## Risks

- Dynamic symbol resolution can fail; add validation treats missing VFIO symbols as invalid files.
- The aggregate coherency flag must stay in sync across add/delete/release or architecture DMA state can be leaked.
- File identity is pointer-based, so duplicate detection relies on matching the same `struct file`.
- sPAPR group lifetime requires balanced `iommu_group_put()` and release from KVM TCE tables.
- Device release walks without taking `kv->lock`; correctness relies on KVM device teardown having exclusive ownership.

## Test/Build Signals

- Build with `CONFIG_KVM_VFIO` should register `KVM_DEV_TYPE_VFIO`; the header stubs cover disabled builds.
- Runtime tests should cover add, duplicate add, delete missing fd, release with active files, and coherency transitions.
- sPAPR builds should exercise `KVM_DEV_VFIO_GROUP_SET_SPAPR_TCE`.
- A missing VFIO provider should produce `-EINVAL` on add rather than crashing.
