# Research: sources/linux/drivers/gpu/drm/i915/i915_pvinfo.h

## Purpose
`i915_pvinfo.h` defines the paravirtualized vGPU information page shared between an i915 guest driver and a host emulator/device model. It documents the MMIO page layout, magic/version fields, guest-to-host notification values, capabilities, resource ballooning data, display readiness, cursor hot spots, page-directory pointers, and execlist context descriptor fields.

## Important APIs/data structures
- `VGT_PVINFO_PAGE` and `VGT_PVINFO_SIZE` define the MMIO location and one-page size of the shared structure.
- `VGT_MAGIC`, `VGT_VERSION_MAJOR`, and `VGT_VERSION_MINOR` identify the interface.
- `enum vgt_g2v_type` defines guest-to-vGPU notifications for PPGTT L3/L4 page table create/destroy and execlist context create/destroy.
- Capability bits include `VGT_CAPS_FULL_PPGTT`, `VGT_CAPS_HWSP_EMULATION`, and `VGT_CAPS_HUGE_GTT`.
- `struct vgt_if` is the packed shared page. It contains identity/capability fields, assigned resource ranges for mappable and nonmappable GMADR, fence count, display status, guest notifications, cursor hot spot values, PDP entries, and execlist context descriptor halves.
- `vgtif_offset(x)` and `vgtif_reg(x)` compute offsets and MMIO register addresses for fields inside the shared page.
- `VGT_DRV_DISPLAY_NOT_READY` and `VGT_DRV_DISPLAY_READY` encode display ownership readiness.

## Control flow
- This header contains no functions. Runtime code maps or accesses fields by using `vgtif_reg(field)` MMIO addresses and writes notification/status fields according to the shared contract.
- The struct layout divides the first half page for host-provided information and the lower half for guest-to-host responses/status.

## Dependencies
- Includes Linux integer types.
- Uses kernel macros such as `BIT`, `offsetof`, `_MMIO`, and `__packed` from the broader i915/kernel include environment.

## Integration points
- Integrated with i915 virtualization/vGPU paths that detect VGT, read assigned graphics memory resource ballooning, notify the host about page tables and contexts, and signal display readiness.
- The packed struct is an ABI-like contract with the host emulator, so field offsets are consumed through MMIO rather than normal in-memory object ownership.

## Risks
- Layout changes are ABI-sensitive. Reordering fields, changing packing, or changing reserved padding can break host/guest compatibility.
- The comment uses "balooning" but the behavior is resource ballooning; consumers must interpret `base` and `size` fields consistently.
- Version fields are fixed at 1.0 here; new capabilities require careful compatibility handling.
- MMIO accesses must use the computed offsets correctly and respect host expectations for notification values.

## Test/build signals
- Build checks ensure the packed struct and MMIO macro references compile in virtualization users.
- Runtime validation should confirm `VGT_MAGIC`, version, capability bits, resource ranges, and display readiness are read/written correctly under a vGPU host.
- ABI tests should compare expected offsets from `vgtif_offset` with host-side definitions.
