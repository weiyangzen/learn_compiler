# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/Makefile

## Purpose

This Makefile defines how the Linux kernel builds the Broadcom `bnxt_en` Ethernet driver from the source files in `drivers/net/ethernet/broadcom/bnxt`. It connects the top-level `CONFIG_BNXT` option to the `bnxt_en.o` composite object and conditionally adds feature-specific objects for traffic-control flower offload, debugfs support, and hardware monitoring.

## Important APIs and Data Structures

- `obj-$(CONFIG_BNXT) += bnxt_en.o` is the main kbuild entry. When `CONFIG_BNXT` is enabled as built-in or module, kbuild emits the composite `bnxt_en` driver object.
- `bnxt_en-y := ...` lists the mandatory object files that always compose the driver when `CONFIG_BNXT` is selected: core driver logic, HWRM command handling, SR-IOV, ethtool, DCB, upper-layer protocol hooks, XDP, PTP, VF representors, devlink, DIM, coredump, and GSO support.
- `bnxt_en-$(CONFIG_BNXT_FLOWER_OFFLOAD) += bnxt_tc.o` conditionally adds traffic-control flower offload implementation.
- `bnxt_en-$(CONFIG_DEBUG_FS) += bnxt_debugfs.o` conditionally adds debugfs integration.
- `bnxt_en-$(CONFIG_BNXT_HWMON) += bnxt_hwmon.o` conditionally adds hardware-monitoring support.

There are no C data structures in this file; its important interface is the kbuild variable contract for composite objects.

## Control Flow

At build time, kbuild evaluates `CONFIG_BNXT`. If the option is disabled, none of the `bnxt_en` object list is linked into the kernel or module. If it is enabled, kbuild compiles the mandatory objects named in `bnxt_en-y` and links them into `bnxt_en.o`.

Kbuild then evaluates the feature flags. Enabling `CONFIG_BNXT_FLOWER_OFFLOAD` appends `bnxt_tc.o`; enabling `CONFIG_DEBUG_FS` appends `bnxt_debugfs.o`; enabling `CONFIG_BNXT_HWMON` appends `bnxt_hwmon.o`. These conditionals define the build-time feature surface of the driver and determine which source files must compile for a given kernel configuration.

## Dependencies

The Makefile depends on Linux kbuild composite-object semantics and on Kconfig symbols declared outside this file: `CONFIG_BNXT`, `CONFIG_BNXT_FLOWER_OFFLOAD`, `CONFIG_DEBUG_FS`, and `CONFIG_BNXT_HWMON`. Each object name depends on a matching C source file in the same directory, including `bnxt.c`, `bnxt_hwrm.c`, `bnxt_sriov.c`, `bnxt_ethtool.c`, `bnxt_dcb.c`, `bnxt_ulp.c`, `bnxt_xdp.c`, `bnxt_ptp.c`, `bnxt_vfr.c`, `bnxt_devlink.c`, `bnxt_dim.c`, `bnxt_coredump.c`, `bnxt_gso.c`, and the optional feature files.

Because this is a driver Makefile, it also depends on the parent kernel build system selecting this directory through the broader networking and Broadcom Ethernet Makefiles. Missing source files, renamed objects, or Kconfig symbol drift will produce build failures or silently omit expected feature code.

## Integration Points

The file integrates the bnxt driver with kernel configuration and module linking. Mandatory objects represent the baseline driver functions: PCI/netdev core, firmware HWRM communication, virtualization, ethtool operations, DCB, ULP support, XDP, PTP timestamping, VF representors, devlink, interrupt moderation, coredump collection, and segmentation offload support. Optional objects integrate with subsystem-specific features only when their configs are enabled.

Downstream integration points include module packaging as `bnxt_en`, symbol resolution across the listed objects, and feature availability observed by users through ethtool, devlink, tc flower offload, debugfs, hwmon, XDP, PTP, and SR-IOV interfaces.

## Risks

The main risk is build composition drift. Adding a new source file without appending its object here can leave code unbuilt, while removing or renaming a source file without updating this Makefile breaks compilation. Optional feature objects must stay guarded by the right Kconfig symbols; otherwise a file can be compiled without its dependencies or omitted even when a user enables the feature.

Object ordering can matter when initialization macros, linker sections, or duplicate symbol resolution are involved, so reordering should be treated as a build-system change rather than cosmetic churn. Another risk is feature skew: baseline code may call functions from optional objects unless the corresponding C code also has matching preprocessor guards or stubs.

## Test and Build Signals

Build validation should include at least one configuration with `CONFIG_BNXT=y` or `m` and all optional feature symbols disabled, plus configurations enabling `CONFIG_BNXT_FLOWER_OFFLOAD`, `CONFIG_DEBUG_FS`, and `CONFIG_BNXT_HWMON`. Successful signals are compilation of every mandatory object into `bnxt_en.o`, successful inclusion of each optional object under its config, and no unresolved symbols at final link or module link time.

Runtime smoke signals for a built driver include module load or built-in probe of supported Broadcom NetXtreme-C/E hardware, netdev registration, ethtool visibility, and optional subsystem visibility when enabled: tc offload hooks for flower support, debugfs entries under debugfs, hwmon device registration, devlink registration, PTP support, XDP attach paths, and SR-IOV/VF representor behavior.
