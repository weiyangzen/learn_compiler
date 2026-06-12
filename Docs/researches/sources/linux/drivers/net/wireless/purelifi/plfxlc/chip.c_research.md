# Research: sources/linux/drivers/net/wireless/purelifi/plfxlc/chip.c

## Purpose
This file provides the small chip-control layer for PLFXLC devices. It initializes chip state, wraps USB control writes for radio power, RX/TX enablement, beacon interval programming, and rate setting, and logs basic device identity during hardware initialization.

## Important APIs/Data Structures
The functions operate on `struct plfxlc_chip`, which embeds `struct plfxlc_usb`, a mutex, unit type, link LED, and beacon state. Public functions include `plfxlc_chip_init()`, `plfxlc_chip_release()`, `plfxlc_chip_init_hw()`, `plfxlc_chip_switch_radio()`, `plfxlc_chip_enable_rxtx()`, `plfxlc_chip_disable_rxtx()`, `plfxlc_chip_set_rate()`, and `plfxlc_set_beacon_interval()`.

## Control Flow
`plfxlc_chip_init()` zeroes the chip, initializes its mutex, and initializes embedded USB state. `plfxlc_chip_init_hw()` prints USB device details and sets a default beacon interval of 100. Radio and rate operations synchronously issue USB request packets through `plfxlc_usb_wreq()`. RX/TX enable first enables TX queues and then RX URBs; disable sends a firmware RX/TX off request before stopping local RX/TX paths.

## Dependencies
This file depends on `chip.h`, `mac.h`, and `usb.h`, plus kernel errno/logging primitives. All hardware operations are delegated to USB helpers and firmware request IDs from `intf.h`.

## Integration Points
`mac.c` calls chip initialization during mac80211 hardware setup and beacon handling. `usb.c` uses chip operations during probe to switch radio on, set rate, enable RX/TX, and during disconnect to disable data paths. `chip.h` exposes conversion helpers between USB, chip, and mac objects.

## Risks
The chip mutex is initialized but this file does not consistently lock around mutable chip fields, so callers must avoid concurrent beacon/radio transitions. `plfxlc_set_beacon_interval()` suppresses duplicate intervals, which is efficient but can hide changes in DTIM or interface type if interval stays the same. USB request failures are propagated for most operations but not for disable.

## Test/Build Signals
Runtime signals include the `plfxlc chip` info line, successful beacon interval write, radio-on request, rate write, RX URB submission, and clean disable on disconnect. Build coverage comes from linking chip symbols into `plfxlc.o`.
