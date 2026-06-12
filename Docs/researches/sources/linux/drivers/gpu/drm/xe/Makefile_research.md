# Research: sources/linux/drivers/gpu/drm/xe/Makefile

## Purpose
This Makefile defines how the Xe DRM driver module is built. It sets local compiler flags, generates workaround out-of-band source/header files, lists core, optional, SR-IOV, display, debugfs, and test objects, and defines header-test rules.

## Important APIs/data structures
`xe-y` is the main object list for `xe.o`. Conditional additions use `xe-$(CONFIG_...)`. `hostprogs := xe_gen_wa_oob` builds the generator for `generated/xe_wa_oob.*` and `generated/xe_device_wa_oob.*`. `obj-$(CONFIG_DRM_XE)` emits `xe.o`; `obj-$(CONFIG_DRM_XE_KUNIT_TEST)` descends into `tests/`. `always-$(CONFIG_DRM_XE_WERROR)` enables header-test targets.

## Control flow
The build first makes generated workaround files from rule inputs. Core objects are always included for Xe. Optional sections add I2C, SVM/userptr, hwmon, perf, configfs, SR-IOV PF pieces, KUnit helpers, display code, i915 shared display objects, debugfs objects, and DP tunnel support depending on config. Every Xe object depends on generated workaround headers through `uses_generated_oob`.

## Dependencies
The file depends on Kbuild infrastructure, the C compiler, `xe_gen_wa_oob`, rule files, i915 display sources, optional subsystem configs, and source/object include paths for generated headers and local headers.

## Integration points
The object lists must match source files and Kconfig symbols. Display integration compiles selected i915 display sources into the Xe module via a custom rule. Header tests run kernel-doc and double-include checks when WERROR is enabled.

## Risks
Object list ordering is requested to stay sorted; unsorted or missing entries can hide build omissions. Display builds depend on i915 paths and compatibility include directories. Generated headers are prerequisites for the full object set; generator failures can break unrelated files. Header-test exclusions must stay aligned with display-disabled configurations.

## Test/build signals
Important signals are module and built-in builds, display-enabled/disabled builds, `CONFIG_PCI_IOV`, debugfs, KUnit, WERROR header tests, and rebuilds after changing workaround rule files.
