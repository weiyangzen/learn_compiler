# Research: sources/linux/drivers/accel/amdxdna/Kconfig

## Purpose
This file defines the Kconfig option for the AMD XDNA accelerator/NPU driver.

## Important APIs/data structures
- `config DRM_ACCEL_AMDXDNA`
- Dependency clauses:
  `depends on AMD_IOMMU`, `DRM_ACCEL`, `PCI && HAS_IOMEM`, and `X86_64`
- Selected helper subsystems:
  `DRM_SCHED`, `DRM_GEM_SHMEM_HELPER`, `FW_LOADER`, `HMM_MIRROR`

## Control flow
When the accel framework is visible, this file adds a tristate option named “AMD AI Engine”. If selected, kbuild can compile the driver either built-in or as the `amdxdna` module. The dependency chain forces the driver into environments with PCI, MMIO, AMD IOMMU support, a 64-bit x86 platform, and the parent accel framework.

## Dependencies
- Hard runtime/platform dependencies encoded directly in Kconfig.
- Several helper frameworks are auto-selected to satisfy driver implementation needs: DRM scheduler, GEM shmem helpers, firmware loading, and HMM.

## Integration points
- Feeds `CONFIG_DRM_ACCEL_AMDXDNA` into `drivers/accel/Makefile` and `drivers/accel/amdxdna/Makefile`.
- Encodes architectural assumptions that match the source files in this subset, especially mailbox/IOMMU/HMM interactions.

## Risks
- Tight platform scoping (`X86_64`, `AMD_IOMMU`) means portability is intentionally limited; attempts to broaden support would require deeper code changes.
- `select` can pull in helper subsystems automatically, so maintainers must ensure those really remain compatible.

## Test/build signals
- Build visibility is an immediate signal: if any dependency is unmet, the option disappears or cannot be enabled.
- The module name is documented as `amdxdna`, matching the Makefile aggregation.
