# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/Makefile

## Purpose
This Makefile defines the RMNET MAP driver composite object and the source files linked into it.

## Important APIs/Data Structures
- `rmnet-y` accumulates object files: `rmnet_config.o`, `rmnet_vnd.o`, `rmnet_handlers.o`, `rmnet_map_data.o`, and `rmnet_map_command.o`.
- `obj-$(CONFIG_RMNET) += rmnet.o` builds the composite when RMNET is enabled.

## Control Flow
There is no runtime control flow. At build time, Kbuild links the listed objects into `rmnet.o`.

## Dependencies
This Makefile depends on `CONFIG_RMNET` from Kconfig and on the listed C files being present and link-compatible.

## Integration Points
It links the configuration/netlink code in `rmnet_config.c` with virtual-device, RX handler, MAP data, and MAP command implementations in sibling files.

## Risks
The listed object order is the module composition contract. Missing any object can cause unresolved symbols or incomplete RMNET behavior. Adding new RMNET implementation files requires updating this Makefile.

## Test/Build Signals
Build with `CONFIG_RMNET=m` or `y` and confirm `rmnet.o` links with no unresolved references.
