# Research: sources/linux/drivers/net/ethernet/dec/Makefile

## Purpose

This Makefile connects the DEC Ethernet vendor directory to the Tulip-family driver subdirectory during kernel builds.

## Important APIs and Data Structures

The only build rule is `obj-$(CONFIG_NET_TULIP) += tulip/`. It tells kbuild to descend into `drivers/net/ethernet/dec/tulip/` when `CONFIG_NET_TULIP` is enabled.

## Control Flow

There is no runtime control flow. Build flow is controlled by the `CONFIG_NET_TULIP` Kconfig symbol: enabled builds include the child directory; disabled builds skip it.

## Dependencies

The rule depends on `NET_TULIP`, defined in `dec/tulip/Kconfig` and made visible through the parent `dec/Kconfig`.

## Integration Points

This is the kbuild bridge between the top-level DEC vendor selection and all Tulip-family objects and modules, including `tulip.o`, `de2104x.o`, `dmfe.o`, and related sibling drivers defined in the child Makefile.

## Risks

Because all child builds are gated behind `CONFIG_NET_TULIP`, any configuration mistake that leaves `NET_TULIP` disabled prevents even independently selectable Tulip-family modules from being considered in this directory.

## Test and Build Signals

Build signals are visible in generated object lists: `CONFIG_NET_TULIP=y` or `m` should cause kbuild to enter `dec/tulip/`; disabling it should produce no objects from that subdirectory.
