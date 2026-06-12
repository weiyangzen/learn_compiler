# Research: sources/linux/drivers/net/ethernet/apm/Kconfig

## Purpose
- This Kconfig file is the vendor-level configuration entry point for Applied Micro Ethernet drivers.
- It does not define options directly; it includes the original X-Gene and X-Gene v2 Ethernet Kconfig files.

## Important APIs/Data Structures
- The only configuration surface is two `source` directives for `drivers/net/ethernet/apm/xgene/Kconfig` and `drivers/net/ethernet/apm/xgene-v2/Kconfig`.
- The effective symbols introduced through this file are `NET_XGENE` and `NET_XGENE_V2`, defined in the child files.

## Control Flow
- During kernel configuration, the networking Kconfig tree reaches this file and then evaluates both child driver menus in order.
- Selection of either child symbol controls whether its subdirectory is built by the sibling Makefile.

## Dependencies
- Depends on the two child Kconfig files existing at the listed relative paths.
- Actual architecture, PHY, MDIO, and GPIO dependencies are expressed in the child files rather than here.

## Integration Points
- Connects the vendor directory to the two APM driver implementations in `xgene/` and `xgene-v2/`.
- Pairs with `sources/linux/drivers/net/ethernet/apm/Makefile`, which maps the child config symbols to subdirectory objects.

## Risks
- Removing or renaming a child source line would hide an entire driver family from configuration.
- Because this file has no guard menu of its own, all dependency precision must remain correct in the child Kconfig files.

## Test/Build Signals
- Configuration validation is that both sourced files parse and expose their expected symbols in menuconfig or equivalent Kconfig tooling.
- Build validation follows from enabling `CONFIG_NET_XGENE` or `CONFIG_NET_XGENE_V2` and seeing the corresponding Makefile entries activate.
