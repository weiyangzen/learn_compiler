# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/mac.h

## Purpose
This header defines the PLFXLC mac80211 state model, TX/RX protocol overlays, rate constants, regulatory constants, and MAC-layer public functions. It is the main shared contract between the USB transport, chip wrapper, and mac80211 operation implementation.

## Important APIs/Data Structures
Important constants encode pureLiFi CCK/OFDM rate hardware values, RX error bits, and regulatory IDs. `struct plfxlc_ctrlset` is the packed transmit control prefix. `struct plfxlc_header`, `struct tx_status`, `struct beacon`, and `struct plfxlc_mac` describe frame overlays, TX status, beacon state, and complete per-hardware MAC state. Inline helpers convert `ieee80211_hw`, chip, and USB pointers back to `struct plfxlc_mac`.

## Control Flow
The header does not execute logic, but its structures control TX/RX memory layout and object ownership. `plfxlc_mac_alloc_hw()` creates the MAC/chip/USB object graph; USB callbacks use inline conversions to report RX/TX completion; chip code uses `plfxlc_mac_get_perm_addr()` for hardware logging.

## Dependencies
It depends on Linux kernel types, mac80211 APIs, and `chip.h`. Because `chip.h` includes `usb.h`, this header participates in tight cross-module type coupling.

## Integration Points
`mac.c` implements all declared MAC functions. `usb.c` calls MAC allocation, release, RX, TX completion, start/stop, and restore paths. `chip.c` uses conversion and permanent address helpers. Module-wide state such as ACK queues, flags, RSSI, CRC errors, and interface type is centralized here.

## Risks
Packed protocol structures with mixed endian fields must match firmware exactly. `struct plfxlc_header` overlays SKB bytes and includes a pointer field, which is not a wire-format-safe member and requires careful use. `struct plfxlc_mac` mixes lock-protected and unprotected fields; callers must respect locking conventions.

## Test/Build Signals
Build signals include correct structure availability across all PLFXLC C files. Runtime signals include correct TX control prefix sizes, stable pointer conversions, accurate permanent MAC assignment, and consistent RSSI/CRC stats exposure.
