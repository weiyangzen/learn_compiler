# Research: sources/linux/drivers/resctrl/Kconfig

## Purpose

This Kconfig file defines build-time configuration for the ARM64 MPAM driver, its debug messages, its KUnit tests, and the resctrl filesystem integration option used by the MPAM implementation.

## Important APIs/Data Structures

- `ARM64_MPAM_DRIVER` is a `menuconfig` boolean depending on `ARM64 && ARM64_MPAM`; it selects `ACPI_MPAM` when ACPI is enabled.
- `ARM64_MPAM_DRIVER_DEBUG` enables debug messages by driving a compiler flag in the Makefile.
- `MPAM_KUNIT_TEST` enables MPAM driver KUnit tests when `KUNIT=y` or through `KUNIT_ALL_TESTS`.
- `ARM64_MPAM_RESCTRL_FS` is an internal boolean defaulting to enabled when both `ARM64_MPAM_DRIVER` and `RESCTRL_FS` are set. It selects resctrl behavior flags `RESCTRL_RMID_DEPENDS_ON_CLOSID` and `RESCTRL_ASSIGN_FIXED`.

## Control Flow

The menu first gates MPAM support behind architecture and CPU MPAM support. If enabled, it exposes debug and KUnit choices. Outside the menu block, `ARM64_MPAM_RESCTRL_FS` is automatically selected when the driver and resctrl filesystem are present, enabling the MPAM-specific resctrl glue to participate in the build.

## Dependencies

The options depend on ARM64 MPAM architectural support, optional ACPI MPAM discovery, KUnit, and generic resctrl filesystem support.

## Integration Points

`ARM64_MPAM_DRIVER` controls whether `mpam.o` is built. `ARM64_MPAM_RESCTRL_FS` controls whether `mpam_resctrl.o` is linked into `mpam.o`. `MPAM_KUNIT_TEST` controls whether test sources included from implementation files are compiled.

## Risks

- `ARM64_MPAM_RESCTRL_FS` is not user-visible and defaults to enabled with `RESCTRL_FS`; unexpected resctrl build failures surface only when both dependencies are present.
- KUnit requires `KUNIT=y`, not module-only KUnit, which narrows test availability.
- The debug option enables `-DDEBUG` globally for the MPAM object, which may increase log volume significantly.

## Test/Build Signals

Expected build signals are `mpam.o` when `CONFIG_ARM64_MPAM_DRIVER=y`, `mpam_resctrl.o` included when `CONFIG_ARM64_MPAM_RESCTRL_FS=y`, and KUnit test code compiled when `CONFIG_MPAM_KUNIT_TEST=y`. Configuration should also show `ACPI_MPAM` selected automatically on ACPI systems.
