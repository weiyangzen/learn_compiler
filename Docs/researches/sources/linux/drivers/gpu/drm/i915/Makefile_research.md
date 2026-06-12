# Research: sources/linux/drivers/gpu/drm/i915/Makefile

## Purpose
- Defines the i915 driver build graph, compiler flags, optional feature objects, selftests, header tests, and final module objects.
- Assembles core driver, GT, GEM, display, encoder/output, firmware/microcontroller, PXP, virtualization, debug, and test code into `i915.o`.

## Important APIs/Data Structures
- `subdir-ccflags-y` adds warning flags, local include path, `-DI915`, and optional `-DNOTRACE` / `-Werror`.
- Object groups include `i915-y`, `gt-y`, and `gem-y`, which are incrementally appended into the final driver.
- Conditional objects are controlled by `CONFIG_COMPAT`, `DEBUG_FS`, `PERF_EVENTS`, `ACPI`, `DRM_FBDEV_EMULATION`, `DRM_I915_DP_TUNNEL`, `DRM_I915_GVT`, `DRM_I915_PXP`, `DRM_I915_CAPTURE_ERROR`, `DRM_I915_SELFTEST`, and `HWMON`.
- Final kbuild targets are `obj-$(CONFIG_DRM_I915) += i915.o` and `obj-$(CONFIG_DRM_I915_GVT_KVMGT) += kvmgt.o`.

## Control Flow
- At build time, kbuild evaluates Kconfig conditionals, expands object lists, includes the GVT Makefile, optionally creates header-test targets, and links the composite i915 object.
- There is no runtime flow, but object inclusion determines which runtime subsystems are present.

## Dependencies
- Depends on Kconfig selections from the main, debug, and profile i915 Kconfig files.
- Includes the display output files in this work item (`dvo_ch7017.o`, `dvo_ch7xxx.o`, `dvo_ivch.o`) as part of modesetting output support.

## Integration Points
- Encodes i915's major internal module boundaries: core, libraries, GT, GEM, display, outputs, PXP, GVT, error capture, selftests, and virtual GPU support.
- Supports shared display code with xe by defining `I915` and keeping display-specific include paths.

## Risks
- The object graph is large and order-sensitive for link coverage; stale object names or missed conditionals cause build/link failures.
- Optional debug/header-test rules can expose documentation or include-order issues only under `DRM_I915_WERROR`.
- PREEMPT_RT handling disables tracepoints globally for i915 through a compile flag, which is a coarse integration choice.

## Test/Build Signals
- Build matrix coverage across major conditionals is the key signal: debugfs, ACPI, fbdev, PXP, GVT, selftests, capture error, HWMON, and WERROR/header tests.
- Link failures and missing object symbols are direct diagnostics for this file.
