# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/Makefile

## Purpose
This Makefile builds the Intel ipw2x00 legacy wireless drivers and their shared `libipw` support library.

## Important APIs/Data Structures
It builds `ipw2100.o` under `CONFIG_IPW2100`, `ipw2200.o` under `CONFIG_IPW2200`, and `libipw.o` under `CONFIG_LIBIPW`. `libipw-objs` is composed from module, TX, RX, wireless extensions, geography, spy, and crypto implementation objects for CCMP, TKIP, and WEP.

## Control Flow
Kbuild includes each object according to its configuration symbol. When `CONFIG_LIBIPW` is enabled, the listed component objects are linked into the aggregate `libipw.o`.

## Dependencies
The Makefile depends on symbols defined in `ipw2x00/Kconfig` and on the presence of each listed source file in the same directory. Crypto and Wireless Extensions dependencies are handled by Kconfig selection.

## Integration Points
The parent Intel Makefile enters this directory when IPW2100 or IPW2200 is selected. The driver objects use the shared `libipw` object built here.

## Risks
If `LIBIPW` is not selected while either driver is enabled, link failures would occur; Kconfig currently prevents that by selecting `LIBIPW`. Adding new libipw modules requires updating `libipw-objs`. Object order can matter for module init/exit and symbol resolution expectations.

## Test/Build Signals
Build `IPW2100`, `IPW2200`, and `LIBIPW` as modules and built-ins. Verify `libipw.o` links all listed crypto and support objects and that both drivers link against the shared library symbols.
