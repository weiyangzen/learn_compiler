# Research: sources/linux/drivers/net/ethernet/toshiba/Kconfig

## Purpose
This Kconfig file defines the Toshiba Ethernet driver menu and the symbols that control PS3 Gelic Ethernet, optional PS3 wireless support, and Toshiba TC35815 PCI Ethernet support.

## Important APIs/Data Structures
- `config NET_VENDOR_TOSHIBA` is the vendor menu gate. It is a boolean, defaults to `y`, and depends on either `PCI && MIPS` or `PPC_PS3`.
- `config GELIC_NET` is a tristate PS3 Gigabit Ethernet driver option depending on `PPC_PS3` and selecting `PS3_SYS_MANAGER`.
- `config GELIC_WIRELESS` is a boolean extension depending on `GELIC_NET && WLAN` and selecting `WIRELESS_EXT`.
- `config TC35815` is a tristate Toshiba TC35815 Ethernet option depending on `PCI && MIPS` and selecting `PHYLIB`.

## Control Flow
There is no runtime control flow. This file controls which driver questions are visible and which compile-time symbols are set for the Toshiba Ethernet directory.

## Dependencies
- PS3 Gelic support is tied to `PPC_PS3` and system-manager support.
- Gelic wireless additionally depends on generic WLAN support and enables Wireless Extensions.
- TC35815 support is limited to PCI-capable MIPS configurations and pulls in phylib.

## Integration Points
- `drivers/net/ethernet/toshiba/Makefile` consumes `CONFIG_GELIC_NET`, `CONFIG_GELIC_WIRELESS`, and `CONFIG_TC35815` to select objects.
- The top-level Ethernet Kconfig hierarchy includes this vendor file so users can enable or skip all Toshiba-related entries through `NET_VENDOR_TOSHIBA`.

## Risks
- Operator precedence in `depends on PCI && MIPS || PPC_PS3` means either PCI/MIPS or PS3 can expose the vendor menu; maintainers should preserve that intended grouping if editing.
- `GELIC_WIRELESS` is not a module option by itself; it changes the object composition of the Gelic driver when `GELIC_NET` is built.
- Disabling `NET_VENDOR_TOSHIBA` hides all child options even though it does not directly build code.

## Test/Build Signals
- Configuration coverage should include `PPC_PS3` with `GELIC_NET`, `GELIC_WIRELESS` enabled/disabled, and `PCI && MIPS` with `TC35815`.
- Build signals are selected objects in the adjacent Makefile: `ps3_gelic.o`, optional `ps3_gelic_wireless.o`, and `tc35815.o`.
