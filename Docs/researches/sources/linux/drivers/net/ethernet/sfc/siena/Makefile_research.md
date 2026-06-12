# Research: sources/linux/drivers/net/ethernet/sfc/siena/Makefile

## Purpose
The Siena Makefile defines the object composition for the `sfc-siena` driver and connects it to `CONFIG_SFC_SIENA`.

## Important APIs/data structures
The central build variable is `sfc-siena-y`, which lists the core objects linked into `sfc-siena.o`: architecture/NIC handling, common lifecycle, channel handling, TX/RX, self-test, ethtool, PTP, MCDI, port, monitor, and related helpers. Conditional object lists append `mtd.o` for `CONFIG_SFC_SIENA_MTD` and `siena_sriov.o` for `CONFIG_SFC_SIENA_SRIOV`.

`obj-$(CONFIG_SFC_SIENA) += sfc-siena.o` is the module/built-in entry point.

## Control flow
Kbuild assembles all objects in `sfc-siena-y` when the Siena driver is enabled. Optional features are linked only when their Kconfig symbols are enabled. There is no runtime control flow here, but the object list determines which compiled symbols must resolve.

## Dependencies
The Makefile depends on Kbuild conventions and the Kconfig symbols defined in `siena/Kconfig`. It also depends on all listed `.c` files providing consistent symbols across the Siena driver.

## Integration points
This file integrates `efx.c`, `efx_common.c`, `efx_channels.c`, `selftest.c`, `ethtool.c`, and `ethtool_common.c` into one driver object. It is the build-level link between the source reports in this work item and the loadable or built-in Siena module.

## Risks
Adding a source file without updating this Makefile leaves code unbuilt. Removing an object can break symbol resolution for function declarations still referenced by other files. Conditional objects must match the `#ifdef CONFIG_SFC_SIENA_*` guards used by the C sources.

## Test/build signals
Successful kernel build with `CONFIG_SFC_SIENA=m` should produce `sfc-siena.ko`. Built-in builds should link `sfc-siena.o` into the kernel image. Enabling `CONFIG_SFC_SIENA_MTD` or `CONFIG_SFC_SIENA_SRIOV` should add the optional object code without unresolved symbols.
