# Research: sources/linux/drivers/net/ipvlan/Makefile

## Purpose

This Makefile declares how the Linux ipvlan and ipvtap drivers are built from objects under `drivers/net/ipvlan`.

## Important APIs/Data Structures

- `obj-$(CONFIG_IPVLAN) += ipvlan.o` builds the ipvlan driver object when `CONFIG_IPVLAN` is enabled.
- `obj-$(CONFIG_IPVTAP) += ipvtap.o` builds ipvtap support when configured.
- `ipvlan-objs := ipvlan_core.o ipvlan_main.o $(ipvlan-objs-y)` defines the core ipvlan composite object.
- `ipvlan-objs-$(CONFIG_IPVLAN_L3S) += ipvlan_l3s.o` conditionally adds L3S support.

## Control Flow

- Kbuild evaluates configuration symbols and selects object targets.
- If ipvlan is enabled, `ipvlan.o` is linked from core and main objects, plus `ipvlan_l3s.o` when `CONFIG_IPVLAN_L3S=y`.
- ipvtap is built independently based on `CONFIG_IPVTAP`.

## Dependencies

- Depends on kernel Kbuild variable expansion and the network driver Kconfig symbols.
- Source dependencies are `ipvlan_core.c`, `ipvlan_main.c`, optional `ipvlan_l3s.c`, and `ipvtap.c`.

## Integration Points

- Integrated by the parent `drivers/net` build.
- Couples config choices to exported ipvlan functionality used by rtnetlink and netdevice registration code.
- Optional L3S build selection must match the stubs in `ipvlan.h`.

## Risks

- Omitting `ipvlan_l3s.o` when `CONFIG_IPVLAN_L3S` is enabled would leave unresolved L3S symbols.
- Adding objects in the wrong composite variable could alter module contents or break built-in linkage.
- ipvtap is selected separately, so changes to shared ipvlan headers must remain compatible with both targets.

## Test/Build Signals

- Build signals are successful `CONFIG_IPVLAN=m/y`, `CONFIG_IPVTAP=m/y`, and `CONFIG_IPVLAN_L3S=y/n` builds.
- Link signals include correct inclusion of `ipvlan_l3s.o` only when configured.
- Runtime signal is successful registration of ipvlan and optional ipvtap link types.
