# Research: sources/linux/net/lapb/Kconfig

## Purpose
This Kconfig entry defines the LAPB data link driver option used by X.25-style reliable link-layer connections.

## Important APIs/data structures
The symbol is `LAPB`, a tristate option named "LAPB Data Link Driver". Help text documents LAPB as the data-link component of X.25 and notes that the module name is `lapb`.

## Control flow
When selected built-in or as a module, the LAPB object list in `net/lapb/Makefile` is compiled. If unset, exported LAPB registration and data path APIs are unavailable to dependent drivers.

## Dependencies
No explicit Kconfig dependencies are listed in this file. The implementation depends on networking core APIs, skbs, netdevice notifiers, timers, and consumers that use ARPHRD_X25 style devices.

## Integration points
This option feeds `net/lapb/Makefile`, which builds `lapb.o` from interface, input, output, subroutine, and timer sources. Higher-level X.25 or LAPB-over-Ethernet drivers call the exported LAPB API when this option is enabled.

## Risks
Because the option has no explicit dependency line, build coverage must ensure all needed networking symbols are available in configurations that expose LAPB. Changing the tristate behavior affects module users expecting a loadable `lapb` module.

## Test/build signals
Build signals include `CONFIG_LAPB=y`, `CONFIG_LAPB=m`, and `CONFIG_LAPB=n` configurations. Expected module artifact for modular builds is `lapb.ko`.
