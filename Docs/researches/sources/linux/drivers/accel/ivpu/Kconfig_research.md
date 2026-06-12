# Research: sources/linux/drivers/accel/ivpu/Kconfig

## Purpose
Declares the kernel configuration surface for the Intel NPU DRM accelerator driver and its optional debug mode.

## Important APIs/Data Structures
- `config DRM_ACCEL_IVPU` is the main tristate feature gate for the driver.
- Dependency set: `DRM_ACCEL`, `X86_64 && !UML`, `PCI`, and `PCI_MSI`.
- Selected helpers: `FW_LOADER`, `DRM_GEM_SHMEM_HELPER`, `GENERIC_ALLOCATOR`, and `WANT_DEV_COREDUMP`.
- `config DRM_ACCEL_IVPU_DEBUG` enables additional debugging behavior and unsafe module parameters.

## Control Flow
Kconfig drives build-time control flow rather than runtime logic:
1. Selecting `DRM_ACCEL_IVPU` causes the `intel_vpu` module to be built.
2. The symbol also pulls in firmware loading, shmem GEM, and coredump support.
3. `DRM_ACCEL_IVPU_DEBUG` adds extra debug-oriented compilation behavior through the Makefile.

## Dependencies
- Depends on DRM accelerator infrastructure and PCI/MSI support.
- Couples directly to `sources/linux/drivers/accel/ivpu/Makefile`, which uses these symbols to choose objects and flags.

## Integration Points
- Build-system integration occurs through `obj-$(CONFIG_DRM_ACCEL_IVPU)` in the Makefile.
- Runtime optional features such as devcoredump and debug-only module params depend on this configuration surface.

## Risks
- The help text narrows support expectations to Meteor Lake or newer x86_64 systems; widening hardware support requires synchronized code changes.
- `DRM_ACCEL_IVPU_DEBUG` explicitly enables unsafe knobs, so enabling it in production kernels increases operational risk.

## Test/Build Signals
- Successful `menuconfig` selection and module build are the primary signals.
- Presence or absence of debug-only behaviors and optional coredump/debugfs objects depends on the selected symbols.
