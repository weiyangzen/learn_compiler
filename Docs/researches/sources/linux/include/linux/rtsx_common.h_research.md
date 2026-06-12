# Research: sources/linux/include/linux/rtsx_common.h

## Purpose
This header holds common constants and the slot callback structure shared by Realtek RTSX PCI and USB card-reader drivers.

## Important APIs/Data Structures
Constants include driver names, SSC depth values, card IDs, clock conversion directions, and `RTSX_REG_PAIR(addr, val)` for packed register/value table entries. `struct rtsx_slot` stores a child `platform_device` pointer and a `card_event` callback.

## Control Flow
The header itself has no active control flow. Parent controller drivers use constants to configure clocks/cards and invoke per-slot `card_event` callbacks when media state changes.

## Dependencies
It forward-declares `struct platform_device` and otherwise depends only on basic integer macro availability.

## Integration Points
`rtsx_pci.h` includes this header. SD/MMC and MemoryStick child platform drivers can use `struct rtsx_slot` to receive card-detect events from the Realtek controller core.

## Risks
`RTSX_REG_PAIR` truncates the value to `u8` and shifts the address into the high 16 bits, so table users must pass register-sized values. Driver-name constants are part of module/platform-device matching.

## Test/Build Signals
Compile both PCI and USB RTSX drivers. Runtime signals include slot registration and callback delivery on card insert/remove events.
