# Research: sources/linux/drivers/net/ethernet/8390/Kconfig

## Purpose

This Kconfig file defines the National Semiconductor 8390-family Ethernet driver menu and individual options for platform, bus, PCMCIA, PCI, Amiga, Macintosh, ARM, ColdFire, SuperH, and Zorro 8390-compatible adapters.

## Important APIs/Data Structures

- `NET_VENDOR_8390` is the vendor-level menu boolean. It depends on `NET_VENDOR_NATSEMI` and defaults to enabled.
- Driver symbols include `AX88796`, `XSURF100`, `HYDRA`, `ARM_ETHERH`, `MAC8390`, `MCF8390`, `NE2000`, `NE2K_PCI`, `APNE`, `PCMCIA_PCNET`, `STNIC`, and `ZORRO8390`.
- `AX88796_93CX6` enables optional external EEPROM support for AX88796.
- Many symbols select `CRC32`; AX88796 selects PHY/MDIO support; NE2000 selects legacy init when built for ISA.

## Control Flow

- The vendor menu appears only when `NET_VENDOR_8390` is enabled.
- Each child option is constrained by architecture, bus, or platform dependencies.
- Enabled symbols are consumed by the 8390 Makefile to build the board driver and, when needed, the shared `8390.o` or `8390p.o` core object.
- Help text communicates module names and intended hardware families.

## Dependencies

- `NET_VENDOR_8390` depends on `NET_VENDOR_NATSEMI`.
- Platform dependencies include `ZORRO`, `ARM && ARCH_ACORN`, `MAC`, `COLDFIRE`, `ISA`, `Q40`, `MACH_TX49XX`, `ATARI_ETHERNEC`, `PCI && HAS_IOPORT`, `AMIGA_PCMCIA`, `PCMCIA && HAS_IOPORT`, and `SUPERH`.
- Selected helper dependencies include `CRC32`, `PHYLIB`, `MDIO_BITBANG`, `EEPROM_93CX6`, `AX88796`, and `AX88796B_PHY`.

## Integration Points

- `CONFIG_APNE` builds `apne.o 8390.o`, tying the Amiga PCMCIA driver to the no-delay 8390 core.
- `CONFIG_NE2000` builds `ne.o 8390p.o`, tying classic NE devices to the delayed-I/O core.
- `CONFIG_NE2K_PCI`, `CONFIG_PCMCIA_PCNET`, and `CONFIG_STNIC` build with `8390.o`.
- Other board-specific drivers may use independent cores or platform support as directed by the Makefile.

## Risks

- The menu spans many old and architecture-specific drivers; dependency mistakes can expose code where required bus APIs do not exist.
- Some options select shared helper libraries while others rely on the 8390 core object, so Makefile and Kconfig must stay aligned.
- `APNE` is gated only by `AMIGA_PCMCIA`; its runtime probe still depends on actual Amiga PCMCIA hardware and inserted card state.

## Test/Build Signals

- Build signal: enabling each symbol should add the object list specified in the Makefile without unresolved 8390 core symbols.
- Dependency signal: architecture-specific options should appear only on their supported platforms or under `COMPILE_TEST` where explicitly allowed.
- Module signal: help text module names should match generated module object names such as `apne`, `ne`, `ne2k-pci`, `pcnet_cs`, and `zorro8390`.
