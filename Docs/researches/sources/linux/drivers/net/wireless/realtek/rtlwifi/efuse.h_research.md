# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/efuse.h

## Purpose
`efuse.h` declares EFUSE constants, packet/shadow structures, SDIO-oriented EFUSE data fields, voltage constants, and shared EFUSE/firmware helper prototypes.

## Important APIs/Data Structures
- Constants define EFUSE IC ID offset, max word unit, init/modify map indices, packet-programming states, repeat threshold, and error handling flag.
- `struct efuse_map` describes offset and byte span metadata for an EFUSE logical item.
- `struct pgpkt_struct` describes an EFUSE programming packet with section offset, word-enable mask, and 8 data bytes.
- `enum efuse_data_item` names logical EFUSE fields such as chip ID, SDIO settings, MAC address, channel plan, and TX power table.
- `struct efuse_priv` stores parsed SDIO-style EFUSE information including IDs, CIS data, MAC address, channel plan, and power tables.
- Prototypes cover raw reads/writes, shadow reads/writes/updates, power switching, hardware info extraction, firmware writes, and EFUSE ops initialization.

## Control Flow
The header itself has no runtime flow. Its packet state constants define the state transitions implemented by `efuse.c` packet read/write routines.

## Dependencies
The declarations reference `struct ieee80211_hw`, `struct rtl_priv`, and integer types supplied by kernel and rtlwifi common headers.

## Integration Points
- Included by `efuse.c`, `pci.c`, and hardware-family code that reads EEPROM/EFUSE data.
- Exposes firmware write helpers to chip-specific firmware download code.
- Provides the shared contract for `rtl_efuse_ops_init()` to attach EFUSE operations to `rtlpriv`.

## Risks
- Typo-like macro `EFUSE_ERROE_HANDLE` is part of the header API and should be changed only with a full user audit.
- The header mixes generic EFUSE APIs with fields that look SDIO-specific, so consumers must know which structures are relevant for their bus.
- No bounds are encoded in shadow read/write prototypes; callers must validate offsets against hardware map sizes.

## Test/Build Signals
- Build validates that `efuse.c` and chip-specific sources agree on prototypes.
- Runtime validation is indirect through successful EEPROM parsing, MAC address population, and firmware download.
