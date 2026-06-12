# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl818x.h

## Purpose
This shared header defines the common RTL818x hardware register layout, bit masks, RF operation interface, non-standard RTL8187SE register address macros, and shared TX/RX descriptor flag enums.

## Important APIs/Data Structures
The central structure is packed `struct rtl818x_csr`, mapping MAC, DMA, TSF, interrupt, TX/RX, EEPROM, analog, GPIO, PHY, RF, timing, QoS, and tally registers. Important bit definitions cover command, interrupt status, TX/RX configuration, EEPROM commands, media state, config registers, TX AGC, contention window, rate fallback, and EDCA fields. `struct rtl818x_rf_ops` abstracts RF `.init`, `.stop`, `.set_chan`, and optional `.calc_rssi`. Descriptor flag enums define shared TX/RX ownership, DMA, encryption, retry/protection, CRC, QoS, and frame-boundary bits.

## Control Flow
The header has no executable control flow. It defines register offsets and flags used by the rtl8180 and rtl8187 code paths to implement device initialization, data path configuration, and RF backends.

## Dependencies
The header assumes kernel integer types, endian types, packed annotations, and mac80211 types are available through includers. The `REG_ADDR*()` macros assume a local variable named `priv` with a `map` member.

## Integration Points
RTL8187 USB code treats `map` as a synthetic register-address base for USB control transfers. RTL8180/RTL8187SE code uses the same structure for PCI/MMIO-style access. RF files implement and return `rtl818x_rf_ops` instances. Non-standard macros support RTL8187SE three-wire and auxiliary registers.

## Risks
Packed register layout must match hardware exactly. The `REG_ADDR*()` macros are context-sensitive because they reference `priv` implicitly. Several unions give the same offsets different meanings across chip variants, so code must select fields by chip generation. Descriptor flag values intentionally overlap between TX and RX meanings.

## Test/Build Signals
Build success across rtl8180 and rtl8187 users validates field names and masks. Runtime validation is broad: reset, interrupts, TX/RX descriptors, EEPROM, RF programming, GPIO, and QoS behavior all depend on this header.
