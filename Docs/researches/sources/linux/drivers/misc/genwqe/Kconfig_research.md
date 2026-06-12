# Research: sources/linux/drivers/misc/genwqe/Kconfig

## Purpose

This file defines the Kconfig options for the IBM GenWQE PCIe accelerator driver. It controls whether the driver is built and whether platform error recovery is enabled by default.

## Important APIs/Data Structures

- `menuconfig GENWQE` is a tristate option named `GenWQE PCIe Accelerator`.
- `GENWQE` depends on `PCI && 64BIT`.
- `GENWQE` selects `CRC_ITU_T`, which is used by the GenWQE driver object set.
- `config GENWQE_PLATFORM_ERROR_RECOVERY` is an integer option dependent on `GENWQE`.

## Control Flow

- When `GENWQE` is enabled as built-in or module, the Makefile can build the GenWQE object bundle.
- The help text points user-space interface documentation to `include/linux/genwqe/genwqe_card.h`.
- `GENWQE_PLATFORM_ERROR_RECOVERY` defaults to `1` on `PPC64` and `0` elsewhere.
- `card_base.c` reads `CONFIG_GENWQE_PLATFORM_ERROR_RECOVERY` during device allocation to initialize `cd->use_platform_recovery`.

## Dependencies

- PCI support is required because the driver binds PCI devices.
- 64-bit architecture support is required by the driver configuration.
- CRC ITU-T support is selected automatically.
- PPC64 changes the default platform recovery setting.

## Integration Points

- Build integration flows into `sources/linux/drivers/misc/genwqe/Makefile` through `CONFIG_GENWQE`.
- Runtime recovery policy integrates with `card_base.c` health monitoring through the generated config symbol.
- User-space tooling is expected to use the UAPI described in `include/linux/genwqe/genwqe_card.h`.

## Risks

- The platform recovery option is typed as `int` rather than `bool`, so code treats it as a numeric policy value.
- Non-PPC64 builds default platform recovery off, which changes fatal-error behavior unless users explicitly configure it.
- Disabling `GENWQE` prevents all GenWQE sub-objects from building, including sysfs/debugfs/device support.

## Test/Build Signals

- Build signal: enabling `CONFIG_GENWQE=m` or `y` should select `CRC_ITU_T` and build the GenWQE card object bundle.
- Configuration signal: on PPC64, `GENWQE_PLATFORM_ERROR_RECOVERY` should default to `1`; on other architectures it should default to `0`.
- Dependency signal: the option should be unavailable when either PCI or 64BIT is disabled.
