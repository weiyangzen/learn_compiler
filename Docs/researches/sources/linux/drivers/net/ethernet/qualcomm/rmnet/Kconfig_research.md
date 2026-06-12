# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/Kconfig

## Purpose
This Kconfig file defines the RMNET MAP driver configuration option. It allows enabling the Qualcomm RMNET module for multiplexing and aggregation protocol handling on IP-mode physical devices.

## Important APIs/Data Structures
- `menuconfig RMNET` declares the tristate driver option.
- `select GRO_CELLS` ensures GRO cell support is available for RMNET virtual devices.
- The help text describes RMNET MAP as an embedded data-path multiplexing/aggregation protocol handler.

## Control Flow
There is no runtime control flow. During kernel configuration, selecting `RMNET` controls whether the RMNET objects listed in the Makefile are built in, built as a module, or omitted.

## Dependencies
The file depends on the surrounding networking driver Kconfig hierarchy. It selects `GRO_CELLS`, which is used by `struct rmnet_priv` and RMNET virtual-device handling.

## Integration Points
The symbol feeds `sources/linux/drivers/net/ethernet/qualcomm/rmnet/Makefile`, where `obj-$(CONFIG_RMNET) += rmnet.o` links the RMNET module.

## Risks
The option defaults to `n`, so RMNET support is absent unless explicitly enabled. Selecting GRO cells is necessary but does not express all runtime dependencies on netlink, rtnl, and virtual netdev support because those are core networking facilities.

## Test/Build Signals
Configuration signal is `CONFIG_RMNET=y` or `m`. Build signal is successful compilation/linkage of `rmnet.o`; runtime signal is the `rmnet` rtnl link kind being registered.
