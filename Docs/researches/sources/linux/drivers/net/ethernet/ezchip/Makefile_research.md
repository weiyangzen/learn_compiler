# Research: sources/linux/drivers/net/ethernet/ezchip/Makefile

## Purpose
This Makefile connects the EZchip NPS management Ethernet Kconfig symbol to its driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_EZCHIP_NPS_MANAGEMENT_ENET) += nps_enet.o` conditionally builds the NPS management Ethernet driver.

## Control Flow
There is no runtime control flow. Kbuild evaluates the config symbol and includes `nps_enet.o` in the built-in or module object list according to whether the option is `y` or `m`.

## Dependencies
- The only direct dependency is the Kconfig symbol declared in `ezchip/Kconfig`.
- Source implementation is `nps_enet.c`, with register/private definitions in `nps_enet.h`.

## Integration Points
- Participates in the parent Ethernet driver build when the EZchip directory is entered.
- Produces the object that registers the `nps_mgt_enet` platform driver.

## Risks
- Any source split would require updating this file, because only `nps_enet.o` is currently listed.
- If Kconfig dependencies are incomplete, this Makefile will still attempt to build the object when the symbol is forced.

## Test/Build Signals
- `CONFIG_EZCHIP_NPS_MANAGEMENT_ENET=y` should link `nps_enet.o` into the kernel.
- `CONFIG_EZCHIP_NPS_MANAGEMENT_ENET=m` should build the module object.
- Disabling the symbol should leave no EZchip NPS object in the build output.
