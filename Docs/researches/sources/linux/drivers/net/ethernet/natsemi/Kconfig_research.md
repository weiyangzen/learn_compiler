# Research: sources/linux/drivers/net/ethernet/natsemi/Kconfig

## Purpose

This Kconfig file exposes National Semiconductor Ethernet drivers, including SONIC variants for Macintosh, MIPS Jazz, and Xtensa platforms plus PCI DP8381x/DP83820 drivers.

## Important APIs/data structures

- `NET_VENDOR_NATSEMI` gates the vendor menu.
- `MACSONIC` supports Macintosh SONIC devices and depends on `MAC`.
- `MIPS_JAZZ_SONIC` supports MIPS Jazz onboard SONIC and depends on `MACH_JAZZ`.
- `NATSEMI` supports DP83810/83815 PCI devices, depends on `PCI`, and selects `CRC32`.
- `NS83820` supports DP83820 PCI gigabit devices and depends on `PCI`.
- `XTENSA_XT2000_SONIC` supports Xtensa XT2000 onboard SONIC and depends on `XTENSA_PLATFORM_XT2000`.

## Control flow

- Enabling the vendor option exposes platform- and PCI-specific child options.
- Kbuild consumes each selected config symbol to build the corresponding object file.

## Dependencies

- Depends on architecture/platform symbols for SONIC platform variants.
- PCI drivers depend on PCI support; `NATSEMI` additionally selects CRC32.
- Relies on matching Makefile rules for each config symbol.

## Integration points

- Controls inclusion of `macsonic`, `jazzsonic`, `natsemi`, `ns83820`, and `xtsonic`.
- Provides user-visible help text and module naming for the NatSemi family.

## Risks

- Platform-specific drivers are only visible on matching architectures, so cross-build coverage requires multiple configs.
- Help text for older hardware is historical and may not mention modern kernel limitations.
- Makefile symbol drift would prevent selected drivers from building.

## Test/build signals

- Kconfig visibility should match platform symbols: Jazz SONIC only with `MACH_JAZZ`, Xtensa SONIC only with XT2000, Macintosh SONIC only with `MAC`.
- `CONFIG_MIPS_JAZZ_SONIC` should build `jazzsonic.o`.
- PCI symbols should build their respective objects when `PCI` is enabled.
