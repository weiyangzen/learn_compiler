# Research: sources/linux/drivers/net/ethernet/3com/Kconfig

## Purpose

This Kconfig file defines the 3Com Ethernet driver menu and the build-time switches for the 3Com drivers in this directory. It gates the vendor submenu and exposes options for EtherLink III, Vortex/Boomerang-era adapters, and Typhoon 3CR990 adapters.

## Important APIs/Data Structures

- `NET_VENDOR_3COM` is the vendor-level boolean. It defaults to enabled when ISA, EISA, PCI, or PCMCIA support is present and controls whether the submenu is visible.
- `EL3` is a tristate for 3c509/3c579 EtherLink III ISA/EISA support.
- `VORTEX` is a tristate for 3c590/3c900-series Vortex, Boomerang, Cyclone, Tornado, Hurricane, and CardBus variants. It depends on PCI or EISA plus `HAS_IOPORT_MAP`, and selects `MII`.
- `TYPHOON` is a tristate for 3CR990-series Typhoon adapters. It depends on PCI and selects `CRC32`.

## Control Flow

- Configuration first evaluates whether `NET_VENDOR_3COM` is selectable from platform bus support.
- When the vendor option is enabled, individual driver options become visible under `if NET_VENDOR_3COM`.
- Enabling a driver symbol causes the corresponding Makefile object to be compiled built-in or as a module.
- Help text documents device families and expected module names for module builds.

## Dependencies

- `NET_VENDOR_3COM` depends on at least one relevant bus family: `ISA`, `EISA`, `PCI`, or `PCMCIA`.
- `EL3` requires ISA or EISA.
- `VORTEX` requires PCI or EISA and port mapping support, and pulls in MII helper support.
- `TYPHOON` requires PCI and pulls in CRC32 support used by multicast hash filtering.

## Integration Points

- The selected symbols are consumed by `sources/linux/drivers/net/ethernet/3com/Makefile`.
- `CONFIG_VORTEX` maps to `3c59x.o`; `CONFIG_TYPHOON` maps to `typhoon.o`; `CONFIG_EL3` maps to `3c509.o`.
- The help text points users to the Vortex documentation and source comments for device-specific behavior.

## Risks

- Incorrect dependencies can expose drivers on architectures without the required bus or I/O primitives.
- `VORTEX` selects `MII`, so removing or weakening that relationship would break its MII helper usage.
- `TYPHOON` depends on firmware at runtime despite only expressing PCI and CRC32 at build time; a successful build does not guarantee the adapter can open.

## Test/Build Signals

- Build signal: each tristate should cause the expected object to appear in the directory build.
- Menu signal: disabling `NET_VENDOR_3COM` should hide the child questions without directly changing kernel behavior.
- Dependency signal: `VORTEX` should be unavailable without `HAS_IOPORT_MAP`, and `TYPHOON` should be unavailable without PCI.
