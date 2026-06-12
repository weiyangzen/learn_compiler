# Research: sources/linux/drivers/bus/Makefile
## Purpose
This Makefile is the Kbuild dispatch table for `drivers/bus/`. It translates the bus-related Kconfig symbols into concrete object files or subdirectories, including the `fsl-mc/` and `mhi/` subsystems.

## Important APIs/Data Structures
The relevant structures are Kbuild assignments such as `obj-$(CONFIG_ARM_CCI) += arm-cci.o`, `obj-$(CONFIG_FSL_MC_BUS) += fsl-mc/`, and `obj-y += mhi/`. These assignments are the build-time mapping between configuration symbols and implementation files.

## Control Flow
At build time Kbuild evaluates each `CONFIG_*` symbol and includes the matching object or directory when the symbol resolves true or module. The file groups some mappings conceptually, such as ARM interconnect drivers and OMAP interconnect drivers, but the actual control flow is simply conditional inclusion by Kbuild.

Because `mhi/` is listed under `obj-y`, the MHI subtree is always descended into, with finer-grained inclusion deferred to `drivers/bus/mhi/Makefile` and Kconfig. In contrast, `fsl-mc/` is only descended into when `CONFIG_FSL_MC_BUS` is enabled.

## Dependencies
This file depends on the symbol names declared in `drivers/bus/Kconfig` and the nested Kconfig files. It also depends on the presence of matching source/object names in this directory tree and on Kbuild's standard object aggregation behavior.

## Integration Points
This Makefile is the direct integration layer between the bus Kconfig menu and the source tree. Missing or incorrect entries here would leave valid configuration symbols unable to produce code, or compile code that cannot be selected by configuration.

The subdirectory entries for `fsl-mc/` and `mhi/` are especially important because they hand control to whole subsystems rather than a single translation unit.

## Risks
The main risk is silent build coverage loss: a source file can exist and be documented in Kconfig yet never be compiled if its `obj-$(CONFIG_...)` line is wrong or missing. Since this file spans many SoC-specific drivers, copy-paste or naming errors can also produce architecture-specific regressions that are easy to miss outside targeted builds.

Always-built subdirectories like `mhi/` also mean mistakes inside nested makefiles may surface even when users do not explicitly care about that hardware family.

## Test/Build Signals
The primary signals are compile products and link composition under different `CONFIG_*` combinations. Reviewing this file alongside `drivers/bus/Kconfig` is also a quick consistency test: each user-visible symbol should normally correspond to an object mapping or a sourced subdirectory with its own Makefile.
