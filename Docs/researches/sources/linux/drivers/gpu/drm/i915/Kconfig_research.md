# Research: sources/linux/drivers/gpu/drm/i915/Kconfig

## Purpose
- Defines the main configuration surface for the Intel i915 DRM driver and its major optional features.
- Captures platform prerequisites, selected helper subsystems, force-probe behavior, error capture/compression, userptr, GVT-g host support, PXP, DP tunneling, and submenus for debugging/profile tuning.

## Important APIs/Data Structures
- `config DRM_I915` is the primary tristate, requiring DRM, x86 PCI, and non-RT kernels while selecting numerous display, KMS, memory-management, synchronization, audio, and ACPI helper symbols.
- Feature configs include `DRM_I915_FORCE_PROBE`, `DRM_I915_CAPTURE_ERROR`, `DRM_I915_COMPRESS_ERROR`, `DRM_I915_USERPTR`, `DRM_I915_GVT_KVMGT`, `DRM_I915_PXP`, and `DRM_I915_DP_TUNNEL`.
- Sources `Kconfig.debug` and `Kconfig.profile` under expert-gated menus.
- `DRM_I915_GVT` is a hidden bool selected by virtualization options.

## Control Flow
- No runtime flow exists; Kconfig evaluation decides which i915 code paths and helper subsystems kbuild will compile and which default module parameters are baked in.

## Dependencies
- Depends on x86 PCI DRM support and excludes PREEMPT_RT.
- Selects display helpers for DP/DSC/HDCP/HDMI, DRM TTM/Buddy memory managers, shmem/tmpfs, I2C/GMBus support, ACPI video dependencies, sync files, and other i915 runtime prerequisites.

## Integration Points
- Drives the large i915 Makefile object graph and optional objects for PXP, GVT, DP tunnel, error capture, selftests, and debugfs.
- The force-probe string becomes the default for the i915 module parameter.

## Risks
- Because i915 selects many subsystems, dependency drift can create invalid kernel configurations or hidden link failures.
- Force-probing unsupported hardware taints the kernel and can expose incomplete platform support.
- Optional features like PXP/GVT/DP tunnel depend on external subsystems being configured coherently.

## Test/Build Signals
- Build matrix coverage should include built-in/module i915, ACPI/no-ACPI, PXP, DP tunnel, capture error, and GVT variants.
- `menuconfig` visibility and module parameter defaults are additional configuration-level signals.
