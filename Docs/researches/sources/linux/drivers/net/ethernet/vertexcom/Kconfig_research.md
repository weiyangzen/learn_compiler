# Research: sources/linux/drivers/net/ethernet/vertexcom/Kconfig

## Purpose
This Kconfig fragment exposes Vertexcom Ethernet support and the MSE102x SPI-attached network chip driver to kernel configuration.

## Important APIs/Data Structures
`NET_VENDOR_VERTEXCOM` is a vendor menu boolean that defaults to `y` and gates the vendor-specific entries. `MSE102X` is a tristate option named "Vertexcom MSE102x SPI" and depends on `SPI`.

## Control Flow
Configuration flow is declarative. If `NET_VENDOR_VERTEXCOM` is disabled, the MSE102x prompt is hidden. If enabled, `MSE102X` can be built-in, modular, or disabled, subject to SPI support.

## Dependencies
The only direct dependency for the driver option is `SPI`. The file also follows the broader Ethernet vendor Kconfig pattern where the parent vendor option controls prompt visibility but does not itself build code.

## Integration Points
The `CONFIG_MSE102X` symbol is consumed by `sources/linux/drivers/net/ethernet/vertexcom/Makefile` to build `mse102x.o`. It integrates with the kernel networking and SPI subsystems through the driver source selected by this symbol.

## Risks
Because `NET_VENDOR_VERTEXCOM` defaults to `y`, build coverage can include this menu by default on configurations that support SPI. The driver option lacks explicit `OF` or `NETDEVICES` style constraints in this file, so dependency mismatches would surface in the C file or subsystem includes rather than here.

## Test/Build Signals
Expected build signals are that `CONFIG_MSE102X=m` produces an `mse102x` module and `CONFIG_MSE102X=y` links the driver built-in. Configuration tests should confirm the MSE102x prompt disappears when `NET_VENDOR_VERTEXCOM=n` and cannot be enabled without `SPI`.
