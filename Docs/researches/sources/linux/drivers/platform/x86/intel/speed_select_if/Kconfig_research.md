# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/Kconfig

## Purpose
Defines Kconfig options for Intel Speed Select Technology interface support.

## Important APIs/Data Structures
The menu depends on `PCI` and `X86_64 || COMPILE_TEST`. `INTEL_SPEED_SELECT_TPMI` is a hidden tristate selected by the user-facing `INTEL_SPEED_SELECT_INTERFACE` when `INTEL_TPMI` is enabled. `INTEL_SPEED_SELECT_INTERFACE` controls the legacy mailbox/MMIO interface modules.

## Control Flow
Kconfig selection decides which object files in the local Makefile are built. Enabling the interface option also selects TPMI support conditionally, letting TPMI SST code build only on TPMI-capable configurations.

## Dependencies
Depends on the kernel Kconfig system, PCI, x86 or compile-test builds, and optionally `INTEL_TPMI`.

## Integration Points
Feeds `speed_select_if/Makefile`, which builds common, MMIO, mailbox PCI/MSR, TPMI core, and TPMI auxiliary driver objects according to these symbols.

## Risks
Because `INTEL_SPEED_SELECT_TPMI` is hidden, it should not be expected to appear as a direct user choice. Misconfigured dependencies can leave TPMI source files unbuilt even when higher-level SST tooling expects `/dev/isst_interface` or `/dev/isst_tpmi`.

## Test/Build Signals
Build signals are module inclusion for `CONFIG_INTEL_SPEED_SELECT_INTERFACE=m/y` and conditional TPMI object inclusion when `CONFIG_INTEL_TPMI` is present.
