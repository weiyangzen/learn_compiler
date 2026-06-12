# Research: sources/linux/drivers/net/ethernet/amazon/Kconfig

## Purpose

This Kconfig fragment defines the Amazon Ethernet vendor menu and the build-time option for the Elastic Network Adapter driver.

## Important APIs/Data Structures

- `NET_VENDOR_AMAZON` is a boolean vendor grouping option, defaulting to `y`, used to show or hide Amazon Ethernet driver options.
- `ENA_ETHERNET` is a tristate option for Elastic Network Adapter support.
- `ENA_ETHERNET` depends on `PCI_MSI`, not being built for big-endian CPUs, and optional PTP clock support through `PTP_1588_CLOCK_OPTIONAL`.
- It selects `DIMLIB` and `NET_DEVLINK`, which are needed by the ENA driver feature set.

## Control Flow

Kconfig control flow is declarative. If `NET_VENDOR_AMAZON` is disabled, the ENA option is not offered. If it is enabled and dependencies are satisfied, `ENA_ETHERNET` can be built in, built as a module, or disabled.

## Dependencies

The file expresses dependencies on PCI MSI, CPU endianness, PTP support, DIMLIB, and devlink. It does not include source code dependencies directly, but the selected symbols support files such as ENA devlink, interrupt moderation, and PTP-related code.

## Integration Points

The symbol `CONFIG_ENA_ETHERNET` is consumed by `sources/linux/drivers/net/ethernet/amazon/Makefile` and `sources/linux/drivers/net/ethernet/amazon/ena/Makefile` to include the ENA directory and build the `ena` object.

## Risks

The explicit `!CPU_BIG_ENDIAN` dependency means the driver is unavailable on big-endian targets. Missing `NET_DEVLINK` or `DIMLIB` selection would break features compiled into the ENA object list. The help text contains an extra quote after `ENA)`, which is harmless for behavior but notable as documentation polish.

## Test/Build Signals

Configuration tests should verify that `CONFIG_ENA_ETHERNET=m` produces the `ena` module and `CONFIG_ENA_ETHERNET=y` links it into the kernel when dependencies are met. Big-endian and no-PCI-MSI configurations should hide or disable the option.
