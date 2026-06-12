# Research: sources/linux/drivers/gpu/drm/xe/Kconfig

## Purpose
This Kconfig file defines the top-level Intel Xe DRM driver options, display support, DP tunnel support, GPU SVM support, SVM pagemap support, force-probe policy, and menus that include debug and profile-guided options.

## Important APIs/data structures
`config DRM_XE` is the main tristate for the `xe` module. `DRM_XE_DISPLAY` controls display support. `DRM_XE_DP_TUNNEL` enables DisplayPort tunnel bandwidth allocation support. `DRM_XE_GPUSVM` and `DRM_XE_PAGEMAP` configure CPU/GPU address mirroring and device memory exposure for SVM. `DRM_XE_FORCE_PROBE` provides a default value for the module parameter.

## Control flow
Kconfig dependency resolution selects required DRM, TTM, scheduling, GPUVM, display-helper, ACPI, sound, and auxiliary-bus support when `DRM_XE` is enabled. Nested menus source `Kconfig.debug` under expert/debug conditions and `Kconfig.profile` for profile-guided scheduler defaults.

## Dependencies
The driver depends on DRM, PCI, 4 KB pages unless compile-test/broken, and several optional subsystem dependencies. It selects TTM, DRM scheduler, GPUVM/GPUSVM, MMU notifier, devcoredump, display helpers, relay, IRQ work, and other kernel subsystems.

## Integration points
The symbols in this file drive `drivers/gpu/drm/xe/Makefile` object selection and conditional code throughout the Xe driver. The force-probe string integrates with module parameters and PCI probing policy.

## Risks
`DRM_XE_DISPLAY` depends on `DRM_XE=m`, which affects built-in configurations. Broad `select` usage can enable subsystem dependencies unexpectedly. Force-probe options can intentionally bind unsupported or block supported PCI IDs, so default values matter for deployment safety.

## Test/build signals
Build signals include `allyesconfig`, `allmodconfig`, module builds, display-disabled builds, SVM-disabled builds, and force-probe string coverage. Kconfig warnings about unmet selects or circular dependencies are important regressions.
