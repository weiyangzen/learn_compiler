# Research: sources/linux/drivers/net/ethernet/dec/tulip/Kconfig

## Purpose

This Kconfig file defines the Tulip-family Ethernet driver options under the DEC vendor menu, including the generic Tulip driver and several related standalone PCI/CardBus drivers.

## Important APIs and Data Structures

Important symbols include `NET_TULIP`, `DE2104X`, `DE2104X_DSL`, `TULIP`, `TULIP_MWI`, `TULIP_MMIO`, `TULIP_NAPI`, `TULIP_NAPI_HW_MITIGATION`, `TULIP_DM910X`, `WINBOND_840`, `DM9102`, `ULI526X`, and `PCMCIA_XIRCOM`.

`DE2104X`, `TULIP`, `WINBOND_840`, `DM9102`, `ULI526X`, and `PCMCIA_XIRCOM` are tristate driver choices. Feature toggles such as `TULIP_NAPI` and `TULIP_MMIO` are bools scoped to `TULIP`. `DE2104X_DSL` is an integer descriptor skip length with range 0 to 31.

## Control Flow

The top-level `NET_TULIP` bool gates the rest of the file. Driver-specific symbols then select required helper libraries such as `CRC32` or `MII`, and depend on bus families such as `PCI` or `CARDBUS`. `TULIP_DM910X` is automatically enabled on SPARC when `TULIP` is enabled, affecting how Davicom DM910x devices are assigned between the generic Tulip driver and `dmfe`.

## Dependencies

The file depends on Kconfig bus symbols and networking build infrastructure. The selected symbols feed the Tulip Makefile and C preprocessor conditionals such as `CONFIG_TULIP_NAPI`, `CONFIG_TULIP_NAPI_HW_MITIGATION`, and `CONFIG_DE2104X_DSL`.

## Integration Points

The child Makefile consumes these symbols to build `de2104x.o`, `dmfe.o`, `tulip.o`, and sibling drivers. The C sources consume feature symbols for descriptor layout, NAPI RX polling, interrupt mitigation, MMIO mode, and platform-specific Davicom handling.

## Risks

Several options are hardware/architecture-sensitive. `DE2104X_DSL` changes descriptor layout and must match cache-coherency needs. `TULIP_NAPI_HW_MITIGATION` trades latency for lower interrupt rate. `TULIP_DM910X` changes which driver claims on-board SPARC DM910x devices.

## Test and Build Signals

Configuration tests should verify that each tristate produces the expected object from the Makefile, dependencies hide options on unsupported buses, and feature toggles produce expected compile-time paths in `interrupt.c`, `de2104x.c`, and the Tulip core.
