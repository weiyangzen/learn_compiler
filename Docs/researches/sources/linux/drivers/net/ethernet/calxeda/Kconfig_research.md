# Research: sources/linux/drivers/net/ethernet/calxeda/Kconfig

## Purpose

This Kconfig file exposes the Calxeda XGMAC Ethernet driver option. It defines a single `tristate` symbol, `NET_CALXEDA_XGMAC`, for the 1G/10G XGMAC Ethernet IP found on Calxeda Highbank platforms.

## Important APIs/Data Structures

- `config NET_CALXEDA_XGMAC` is the only configuration symbol in this file.
- The prompt is `Calxeda 1G/10G XGMAC Ethernet driver`.
- The option depends on `HAS_IOMEM` and on either `ARCH_HIGHBANK` or `COMPILE_TEST`.
- It selects `CRC32`.

## Control Flow

The file is declarative. When the architecture is Highbank, or when compile-test builds are enabled, the XGMAC option can be selected as built-in or module. The Makefile then maps this symbol to `xgmac.o`.

## Dependencies

The driver requires memory-mapped I/O and is normally limited to Calxeda Highbank systems. `COMPILE_TEST` allows wider build coverage on other architectures. `CRC32` is selected because the driver source depends on CRC32 functionality, likely for address filtering or frame-related hashing.

## Integration Points

The symbol integrates with `sources/linux/drivers/net/ethernet/calxeda/Makefile`, which builds `xgmac.o` when `NET_CALXEDA_XGMAC` is enabled. It also integrates with the broader Ethernet vendor Kconfig tree through the directory hierarchy, though this file itself contains only the device-level option.

## Risks

Because the file has no vendor wrapper option, visibility depends on how the parent Ethernet Kconfig includes the Calxeda directory. The `ARCH_HIGHBANK || COMPILE_TEST` guard intentionally narrows normal users to matching hardware; missing `COMPILE_TEST` can hide the option on non-Highbank build bots. Any source dependency beyond `HAS_IOMEM` and `CRC32` would need to be represented here to prevent build failures.

## Test/Build Signals

Build coverage should include `NET_CALXEDA_XGMAC=m` or `y` on `ARCH_HIGHBANK`, plus `COMPILE_TEST=y` coverage on another architecture. Expected output is `drivers/net/ethernet/calxeda/xgmac.o` or the corresponding module. Kconfig should automatically select `CRC32`.
