# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.h

## Purpose
`mt76_connac3_mac.h` defines Connac3 MAC descriptor and RX vector bitfields. It covers TX/RX descriptor layouts, RX status formats, HE/EHT PHY vector fields, TX free/status fields, CT metadata, queue ids, packet formats, management types, and fragment states for newer Connac hardware.

## Important APIs/Data Structures
- Queue and packet enums define LMAC queues, TX header format, packet type, port id, MCU port queue id, management type, and fragment state.
- RXD fields describe packet length/type, software packet type map, WLAN index, RX groups, security status, BSSID, header translation, band, checksum/FCS, payload format, and group 4 header data.
- PRXV/CRXV fields cover HE/EHT RU allocation, RCPI, NSS, TXBF, TX mode, frame mode, GI, STBC, DCM, LDPC extra symbol, PE disambiguity, UL/DL, MU AID, beam change, Doppler, BSS color, TXOP, spatial reuse, SIG MCS, and LTF symbols.
- TXD fields describe queue id, packet format, own MAC, TID, BIP, header format, WLAN index, power/max-time, fragments, fixed bandwidth/rate, PN, status pid, source, checksum, A-MSDU, and TXP buffer metadata.
- TX free/TXS fields describe freed MSDU ids, status, WCID, byte/count stats, retries, noise, RCPI, and PPDU/MPDU formats.

## Control Flow
This header is declarative. Connac3 runtime code uses the masks to parse RX vectors, generate radiotap metadata, write TX descriptors, and process TX-free/TX-status notifications.

## Dependencies
- Uses kernel `BIT`/`GENMASK` macros and shared mt76/mac80211 PHY type conventions.
- Consumed by `mt76_connac3_mac.c` and Connac3 chip-specific drivers.

## Integration Points
- `mt76_connac3_mac.c` relies on the HE/EHT RXV masks when filling radiotap structures.
- Shared declarations in `mt76_connac.h` expose the Connac3 decode helpers to driver RX paths.
- Descriptor constants provide a generation-specific alternative to `mt76_connac2_mac.h`.

## Risks
- Several fields differ from Connac2 bit positions; using the wrong generation header will corrupt descriptor parsing.
- Hardware ABI masks must stay aligned with firmware/hardware revisions.
- Some macros describe high/low fragments of a field, such as RU3 low/high; callers must combine them correctly.
- EHT definitions are newer and more likely to need updates as kernel radiotap support evolves.

## Test/Build Signals
- Build across Connac3 drivers validates field names used by implementation files.
- Runtime RX monitor captures should show correct HE/EHT metadata.
- TX-free/TX-status accounting on Connac3 devices should match packet ids, retries, bytes, and rates.
