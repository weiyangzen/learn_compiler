# Research: sources/linux/drivers/net/ethernet/dec/tulip/eeprom.c

## Purpose

This file provides serial EEPROM reading and SROM media-table parsing for the multipart Tulip driver. It translates board EEPROM contents into `struct tulip_private` media capabilities and mediatable state used by media selection and link handling.

## Important APIs and Data Structures

The exported internal functions are `tulip_parse_eeprom(struct net_device *dev)` and `tulip_read_eeprom(struct net_device *dev, int location, int addr_len)`.

`eeprom_fixups[]` contains substitute media tables for known old-style EEPROM layouts. `block_name[]` names media block types for diagnostics. The code fills `struct mediatable` and `struct medialeaf` objects referenced from `struct tulip_private`, with fields such as default media, leaf count, CSR12/CSR15 settings, MII/non-MII presence, reset blocks, and per-leaf data pointers.

## Control Flow

`tulip_parse_eeprom()` starts by detecting old-style station-address-only EEPROMs. For missing EEPROMs on multiport boards, it can reuse the last parsed mediatable. For known old formats, it patches substitute media control data into the EEPROM buffer based on MAC prefixes.

For valid media tables, it uses the table offset stored in EEPROM, reads default media, optional CSR12 direction, and leaf count, then allocates a mediatable. It iterates compact and extended media blocks, classifies MII, non-MII, reset, and Davicom special delay blocks, sets advertised capabilities, captures CSR15 direction/value data, and logs parsed media entries. On GSC/HPPA systems, `tulip_build_fake_mediatable()` can synthesize a mediatable for cards without standard SROM.

`tulip_read_eeprom()` bit-bangs the EEPROM read command through CSR9: assert chip select, shift command/address bits, clock in 16 data bits, deassert chip select, and optionally byte-swap for `HAS_SWAPPED_SEEPROM`.

## Dependencies

The file depends on `tulip.h` for Tulip private state, media constants, EEPROM fixup structures, and CSR definitions. It uses PCI device-managed allocation, unaligned access helpers, and MMIO accessors.

## Integration Points

Tulip core probe code reads raw EEPROM words and calls `tulip_parse_eeprom()` before media selection. Parsed mediatables are later used by media selection code, 21142/21143 link logic, timers, and MII setup.

## Risks

SROM parsing is bounds-sensitive and handles many legacy malformed layouts. Reusing static `last_mediatable` and `last_ee_data` for multiport boards assumes probe ordering. Substitute fixups are MAC-prefix-based and can misclassify boards. Leaf data points into `tp->eeprom`, so EEPROM buffer lifetime must outlive mediatable use.

## Test and Build Signals

Build success requires multipart `tulip.o` linkage. Runtime signals include parsed media log messages, correct advertised capabilities, working media selection across old-style and standard SROM boards, successful EEPROM reads at both 6- and 8-bit address lengths, and no out-of-bounds warnings from malformed EEPROM data.
