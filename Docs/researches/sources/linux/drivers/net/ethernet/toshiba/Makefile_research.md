# Research: sources/linux/drivers/net/ethernet/toshiba/Makefile

## Purpose
This Makefile maps Toshiba Ethernet Kconfig symbols to the object files built for PS3 Gelic networking and the Toshiba TC35815 Ethernet driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_GELIC_NET) += ps3_gelic.o` builds the composite Gelic object when PS3 Ethernet is enabled.
- `gelic_wireless-$(CONFIG_GELIC_WIRELESS) += ps3_gelic_wireless.o` conditionally adds wireless support to the Gelic object list.
- `ps3_gelic-objs += ps3_gelic_net.o $(gelic_wireless-y)` composes `ps3_gelic.o` from the core Ethernet source and optional wireless source.
- `obj-$(CONFIG_TC35815) += tc35815.o` builds the TC35815 driver when configured.

## Control Flow
There is no runtime control flow. Build-time object composition follows the Kconfig symbols from `Kconfig`.

## Dependencies
- Depends on `CONFIG_GELIC_NET`, `CONFIG_GELIC_WIRELESS`, and `CONFIG_TC35815` being set by the Toshiba Ethernet Kconfig entries.
- The optional wireless object is folded into `ps3_gelic.o`; it is not emitted as a standalone top-level module here.

## Integration Points
- The kernel build system uses this file when the Toshiba Ethernet directory is visited from the parent networking Makefile.
- `ps3_gelic_net.o` is the mandatory PS3 Gelic component, while `ps3_gelic_wireless.o` extends the same module when wireless support is configured.

## Risks
- Because wireless support is linked into `ps3_gelic.o`, mismatched Kconfig dependencies can surface as unresolved symbols in the Gelic module rather than a separate wireless module.
- Object names must stay aligned with source filenames and module naming promised by Kconfig help text.

## Test/Build Signals
- `CONFIG_GELIC_NET=m` should produce a `ps3_gelic` module containing `ps3_gelic_net.o`.
- Enabling `CONFIG_GELIC_WIRELESS=y` alongside Gelic should add `ps3_gelic_wireless.o` to that composite object.
- `CONFIG_TC35815=m` or `y` should include `tc35815.o` independently of Gelic.
