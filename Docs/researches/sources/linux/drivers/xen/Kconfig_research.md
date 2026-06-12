# Research: sources/linux/drivers/xen/Kconfig

## Purpose
This Kconfig menu declares Xen driver support options and their dependency graph. It controls memory ballooning, Xen filesystem and userspace devices, backend/frontend driver support, ACPI/EFI integration, grant/DMA features, virtio-on-Xen behavior, and architecture-specific capabilities.

## Important APIs/data structures
The important entries include `XEN_BALLOON`, `XEN_BALLOON_MEMORY_HOTPLUG`, `XEN_DEV_EVTCHN`, `XEN_BACKEND`, `XENFS`, `XEN_GNTDEV`, `XEN_GRANT_DEV_ALLOC`, `SWIOTLB_XEN`, PCI backend/stub options, PV calls frontend/backend, `XEN_ACPI_PROCESSOR`, `XEN_MCE_LOG`, `XEN_EFI`, `XEN_AUTO_XLATE`, `XEN_ACPI`, `XEN_SYMS`, `XEN_UNPOPULATED_ALLOC`, `XEN_GRANT_DMA_OPS`, and `XEN_VIRTIO`.

## Control flow
There is no runtime control flow. Configuration symbols select or gate object inclusion, default module/builtin choices, and dependency-visible features during kernel configuration.

## Dependencies
The menu depends on `XEN`. Individual entries depend on architecture symbols, ACPI/EFI/PCI/BLOCK/INET/TARGET_CORE/VIRTIO support, `XEN_DOM0`, `XEN_BACKEND`, memory hotplug, DMA, MMU notifier, and other subsystem symbols.

## Integration points
The symbols are consumed by `drivers/xen/Makefile`, architecture code, grant/balloon/event drivers, xenfs, PCI backends, ACPI processor support, EFI runtime setup, and virtio grant-DMA paths.

## Risks
Incorrect dependencies can expose drivers on unsupported architectures, hide required Dom0 functionality, or create missing-symbol builds. Defaults such as ballooning and xenfs being enabled by default affect common Xen guest configurations. Security-sensitive features include grant access devices, privcmd hypercall passthrough, and unpopulated memory mappings.

## Test/build signals
Build validation should include PV, PVHVM, ARM/ARM64, x86 Dom0, non-Dom0 guest, module and builtin variants. Kconfig checks should verify dependency closure for grant DMA, virtio grant enforcement, PCI backends, ACPI processor, EFI, and memory hotplug combinations.
