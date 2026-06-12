# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/chip.h

## Purpose
This header defines the PLFXLC chip abstraction layered above USB transport and below mac80211 operations. It provides chip state, radio/unit enums, multicast hash representation, chip operation prototypes, and conversion helpers.

## Important APIs/Data Structures
`enum unit_type` distinguishes station and AP unit roles. `struct plfxlc_chip` embeds `struct plfxlc_usb`, owns a mutex, and tracks unit type and beacon programming state. `struct plfxlc_mc_hash` carries a 64-bit multicast filter split into low/high words. Inline helpers include `plfxlc_usb_to_chip()` and `plfxlc_mc_add_all()`.

## Control Flow
The header has no runtime control flow. Its prototypes describe the lifecycle: initialize chip/USB state, initialize hardware, switch radio, enable/disable RX/TX, set rate, set beacon interval, and release resources.

## Dependencies
It includes mac80211 declarations and `usb.h`, creating a bidirectional relationship: the chip owns USB state, and USB/mac code convert back to chip/mac containers. This coupling is central to the PLFXLC object model.

## Integration Points
`mac.h` embeds `struct plfxlc_chip` in `struct plfxlc_mac`. `usb.c` and `mac.c` call chip operations from probe, disconnect, start, and beacon paths. Firmware request IDs used by chip operations are defined through the USB/interface headers.

## Risks
Including `usb.h` from `chip.h` and `chip.h` from `mac.h` creates tight header coupling that can make refactors fragile. The mutex purpose is documented broadly as protecting chip data, but callers need discipline because not all operations lock internally.

## Test/Build Signals
Compile signals include correct container conversions among `plfxlc_usb`, `plfxlc_chip`, and `plfxlc_mac`. Runtime signals are indirect through successful chip init, radio switching, rate setting, and RX/TX lifecycle.
