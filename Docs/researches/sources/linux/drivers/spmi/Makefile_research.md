# Research: sources/linux/drivers/spmi/Makefile

## Purpose
This Makefile maps SPMI Kconfig symbols to the framework and controller object files built by kbuild.

## Important APIs/data structures
The important build variables are `obj-$(CONFIG_SPMI)`, `obj-$(CONFIG_SPMI_APPLE)`, `obj-$(CONFIG_SPMI_HISI3670)`, `obj-$(CONFIG_SPMI_MSM_PMIC_ARB)`, and `obj-$(CONFIG_SPMI_MTK_PMIF)`. The core `CONFIG_SPMI` line builds both `spmi.o` and `spmi-devres.o`.

## Control flow
When `CONFIG_SPMI` is enabled, kbuild includes the SPMI core and devres helpers. Each controller symbol conditionally adds one object: Apple adds `spmi-apple-controller.o`, Hisilicon adds `hisi-spmi-controller.o`, Qualcomm adds `spmi-pmic-arb.o`, and MediaTek adds `spmi-mtk-pmif.o`.

## Dependencies
This file depends directly on the Kconfig symbols from `drivers/spmi/Kconfig` and the existence of the referenced C sources. It relies on standard kbuild semantics where `y` links objects built-in and `m` builds them as modules where legal.

## Integration points
The devres helper object is tied to the core framework rather than each controller. Controller drivers that call `devm_spmi_controller_alloc()` or `devm_spmi_controller_add()` therefore receive those helpers whenever `CONFIG_SPMI` is active. The Makefile also connects the Qualcomm controller source not listed in this work item through `CONFIG_SPMI_MSM_PMIC_ARB`.

## Risks
If `CONFIG_SPMI` is disabled, no controller object can be built through this directory because the Kconfig menu hides the controller symbols. Adding a controller requires touching both Kconfig and this Makefile; mismatches would produce selectable options that build nothing or object references with no reachable config.

## Test/build signals
Build signals are simple object inclusion checks: enabling only `CONFIG_SPMI` should build `spmi.o` and `spmi-devres.o`; enabling each platform symbol should add exactly the matching controller object; modular builds should produce corresponding modules when the symbol is `m`; and all referenced object names should match source filenames.
