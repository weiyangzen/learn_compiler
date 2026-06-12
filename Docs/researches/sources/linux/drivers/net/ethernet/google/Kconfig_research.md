# Research: sources/linux/drivers/net/ethernet/google/Kconfig

## Purpose
`google/Kconfig` defines the kernel configuration menu for Google Ethernet devices and the `GVE` driver option for Google Virtual NIC support.

## Important APIs/Data Structures
- `config NET_VENDOR_GOOGLE` is a boolean vendor menu gate, defaulting to `y`.
- `if NET_VENDOR_GOOGLE` scopes Google-specific device options.
- `config GVE` is a tristate option for the gVNIC driver.
- `GVE` depends on `PCI_MSI` and either `X86` or `CPU_LITTLE_ENDIAN`.
- `GVE` depends on `PTP_1588_CLOCK_OPTIONAL` and selects `PAGE_POOL`.

## Control Flow
Kconfig controls build-time visibility and selection. If `NET_VENDOR_GOOGLE` is disabled, the `GVE` prompt is skipped. If `GVE=y` or `GVE=m`, the makefiles can compile the gve driver built-in or as a module.

## Dependencies
- Kernel Kconfig infrastructure.
- PCI MSI support is required by the device/driver interrupt model.
- The architecture constraint limits the driver to x86 or little-endian CPUs.
- Optional PTP clock support is represented through `PTP_1588_CLOCK_OPTIONAL`.
- `PAGE_POOL` is selected because the Rx buffer implementation uses page-pool facilities.

## Integration Points
- `drivers/net/ethernet/google/Makefile` uses `obj-$(CONFIG_GVE)` to include the `gve/` directory.
- `google/gve/Makefile` uses the same config symbol to build `gve.o`.
- The module name documented in help text is `gve`.

## Risks
- Incorrect dependencies could expose the driver on unsupported endian or interrupt platforms.
- Selecting `PAGE_POOL` is necessary for code paths declared in `gve.h`; removing it could break builds.
- The help text contains an extra quote after `gVNIC)`, which is cosmetic but visible in source review.

## Test/Build Signals
- `make menuconfig` or `scripts/config` should show `GVE` only under the Google vendor menu.
- Build tests should cover `CONFIG_GVE=m`, `CONFIG_GVE=y`, and `CONFIG_GVE=n`.
- Dependency tests should verify unavailable configs hide or reject `GVE`.
