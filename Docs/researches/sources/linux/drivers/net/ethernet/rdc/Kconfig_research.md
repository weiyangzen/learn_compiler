# Research: sources/linux/drivers/net/ethernet/rdc/Kconfig

## Purpose

This Kconfig file defines the RDC Ethernet vendor menu and the `R6040` driver option for RDC R6040 Fast Ethernet MACs.

## Important APIs/Data Structures

- `NET_VENDOR_RDC` is the vendor gate; disabling it hides RDC-specific Ethernet options.
- `R6040` is a tristate option for building the RDC R6040 driver built-in, as a module, or not at all.
- `R6040` selects `CRC32`, `MII`, and `PHYLIB`, matching the driver's multicast/hash, MII, and phylib usage.

## Control Flow

- Kconfig evaluation first checks `NET_VENDOR_RDC`, which depends on `PCI`.
- If the vendor option is enabled, `R6040` becomes available and can be selected as `y`, `m`, or `n`.
- There is no runtime control flow in this file.

## Dependencies

- Depends on the broader kernel Kconfig system and PCI support.
- Selects helper subsystems consumed by `r6040.c`: CRC32, MII, and PHYLIB.

## Integration Points

- The `R6040` symbol is consumed by `drivers/net/ethernet/rdc/Makefile` to build `r6040.o`.
- The symbol controls whether the PCI driver in `r6040.c` is compiled into the kernel or emitted as module `r6040`.

## Risks

- Removing selected dependencies would break driver compilation or runtime PHY integration.
- The vendor gate does not affect the kernel by itself; it only controls option visibility, so tests must enable `R6040` directly or through configs.
- The help text identifies module name and target SoCs, which should stay aligned with the driver.

## Test/Build Signals

- Build signal: enabling `CONFIG_R6040=m` should produce an `r6040` module when PCI networking is enabled.
- Config signal: disabling `CONFIG_NET_VENDOR_RDC` should hide the `R6040` prompt.
- Dependency signal: generated configs should include the selected CRC32, MII, and PHYLIB support when `R6040` is enabled.
