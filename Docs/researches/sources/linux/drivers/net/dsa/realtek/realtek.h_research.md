# Research: sources/linux/drivers/net/dsa/realtek/realtek.h

## Purpose
This header defines the shared Realtek DSA driver contract. It contains private driver state, variant and operation tables, VLAN/MIB helper data structures, common helper prototypes, and external chip variant declarations used by Realtek transport and chip drivers.

## Important APIs/Data Structures
- `struct realtek_priv` stores device state, reset controls, GPIO/MDIO resources, regmaps, locks, DSA switch, IRQ domain, variant metadata, VLAN state, MIB counters, and per-chip data.
- `struct realtek_ops` is the chip operation vtable for detection, reset, setup, MIB, VLAN, port enable, and PHY access.
- `struct realtek_variant` binds DSA ops, chip ops, phylink MAC ops, SMI command bytes, clock delay, and chip-private allocation size.
- `struct rtl8366_mib_counter`, `struct rtl8366_vlan_mc`, and `struct rtl8366_vlan_4k` model shared RTL8366-style counters and VLAN entries.
- Helper prototypes expose VLAN, MIB, ethtool, and bridge VLAN operations implemented by the common RTL8366 support files.

## Control Flow
The header itself has no runtime flow. It defines the callback and state model used by transports to create regmaps and by chip drivers to implement DSA behavior. Transport probe paths populate `realtek_priv`, select a `realtek_variant`, then common and chip-specific callbacks operate through the vtables declared here.

## Dependencies
- Linux PHY, platform device, GPIO descriptor, reset, and DSA headers.
- Regmap and phylink types are referenced through included or forward declarations.
- Common/chip implementation files provide the declared helper functions and external variants.

## Integration Points
- `realtek-mdio.c` and `realtek-smi.c` initialize transport-specific fields in `realtek_priv`.
- Common RTL83xx code consumes `realtek_variant` and `realtek_ops` to detect and register switches.
- RTL8366 and RTL8365MB subdrivers expose `rtl8366rb_variant` and `rtl8365mb_variant`.
- DSA and phylink callbacks are reached through the variant pointers.

## Risks
- `realtek_priv` is shared across transport, common, and chip code; field semantic changes can ripple widely.
- Vtable callbacks are optional only where callers handle NULL; missing required callbacks can cause probe or runtime failures.
- The reset timing constants affect hardware sequencing across variants.
- The `buf[4096]` scratch area and `chip_data` pointer require careful lifetime and size discipline.

## Test/Build Signals
- Build signal: all Realtek transport and chip files include this header, so struct/prototype mismatches fail compilation.
- Runtime signal: successful chip detection, DSA registration, VLAN programming, MIB reads, and PHY operations validate the shared state contract.
- Review signal: changes to `realtek_ops` or `realtek_variant` require updating every variant initializer and caller.
