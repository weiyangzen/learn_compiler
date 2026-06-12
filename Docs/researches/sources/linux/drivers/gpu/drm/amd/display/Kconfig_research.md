# Research: sources/linux/drivers/gpu/drm/amd/display/Kconfig

## Purpose

This Kconfig file defines configuration options for the AMD display engine within the AMDGPU DRM driver. It controls whether DC display support, floating-point DC support, Southern Islands DC support, DC debug breakpoints, and secure display support are available.

## Important APIs and Data Structures

- `menu "Display Engine Configuration"` is gated by `DRM && DRM_AMDGPU`.
- `DRM_AMD_DC` enables the new AMD display core engine, defaults to yes, selects CEC and optional HDA component support, and selects `DRM_AMD_DC_FP` when kernel FPU support and compiler/architecture constraints allow it.
- `DRM_AMD_DC_FP` is an internal boolean for floating-point support required by DCN SoCs.
- `DRM_AMD_DC_SI` enables DC support for Southern Islands ASICs when SI and DC are enabled.
- `DEBUG_KERNEL_DC` enables KGDB break behavior in DC assertions.
- `DRM_AMD_SECURE_DISPLAY` enables secure display debugfs CRC support and depends on DC FP plus debugfs.

## Control Flow

Kconfig evaluates the AMDGPU/DRM menu guard, then applies per-option dependencies and selected symbols. Enabling `DRM_AMD_DC` can automatically select CEC support, audio component linkage, and floating-point support depending on architecture and compiler constraints. Downstream Makefiles use these symbols to include display manager and FPU-specific objects.

## Dependencies

The options depend on DRM, AMDGPU, architecture FPU support, compiler constraints, KGDB, DEBUG_FS, and SI support symbols. The `DRM_AMD_DC` dependency contains explicit architecture exceptions for a known Clang stack-frame issue.

## Integration Points

`drivers/gpu/drm/amd/display/Makefile` and `amdgpu_dm/Makefile` consume `CONFIG_DRM_AMD_DC` and `CONFIG_DRM_AMD_DC_FP`. Kernel configuration tools expose these options to builders. Display core code uses these symbols for conditional compilation.

## Risks

The architecture/compiler dependency is safety-critical because unsupported Clang builds can produce excessive stack frames in bandwidth calculation code. Secure display depends on debugfs and firmware cooperation, so enabling the config alone is not a complete runtime guarantee. Southern Islands support is opt-in and constrained by both SI and DC.

## Test and Build Signals

Build matrix signals include DC enabled/disabled, DC FP selected on supported architectures, Clang builds on constrained architectures, SI DC builds, KGDB debug builds, and secure display debugfs builds. Runtime signals include AMDGPU display initialization with DC, audio component integration when selected, and presence of secure display debugfs CRC controls when configured.
