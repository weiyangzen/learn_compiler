# Research: sources/linux/drivers/net/wireless/intersil/Kconfig

## Purpose
This Kconfig file introduces the Intersil wireless vendor menu and gates access to Intersil-specific driver options.

## Important APIs/data structures
The key symbol is `WLAN_VENDOR_INTERSIL`, a boolean menu option defaulting to `y`. When enabled, it sources `drivers/net/wireless/intersil/p54/Kconfig`.

## Control flow
The configurator first presents the vendor-level option. If selected, the nested p54 driver options become visible; if not, those questions are skipped without directly changing kernel code outside the menu selection.

## Dependencies
This file depends on the kernel Kconfig system and the relative p54 Kconfig include path.

## Integration points
It is integrated from the broader wireless driver Kconfig hierarchy and controls visibility for the Prism54 softmac configuration symbols.

## Risks
Changing the default or source path can hide the p54 drivers from normal configuration flows. Because the symbol is a vendor menu gate rather than a build object itself, downstream driver symbols still need their own dependencies.

## Test/build signals
Configuration signals are the presence of the "Intersil devices" menu and visibility of p54 options when enabled. Build output is indirectly affected through p54 symbols selected below this menu.
