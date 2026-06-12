# Research: sources/linux/drivers/net/can/sja1000/peak_pcmcia.c

## Purpose
This file implements the PEAK-System PCAN-PC Card PCMCIA SJA1000 adapter driver. It maps IO space, detects up to two channels, manages card LEDs and CAN connector power, and dispatches shared interrupts to the SJA1000 core.

## Important APIs/data structures
- `struct pcan_pccard` stores the PCMCIA device, channel descriptors, cached CCR, firmware version, mapped IO address, and LED timer.
- `struct pcan_channel` tracks each netdev and previous byte counters for LED activity.
- `pcan_write_canreg()` hooks SJA1000 mode writes to update LEDs.
- EEPROM/SPI helpers power CAN connectors through card-specific common registers.
- `pcan_isr()` fans a shared PCMCIA IRQ out to registered SJA1000 channels.

## Control flow
PCMCIA probe requests IO resources, enables the device, allocates card state, maps IO ports into iomem form, records firmware version, detects channels, initializes the LED timer, requests the IRQ, and powers CAN connectors. Channel detection resets both channels through CCR, releases reset, allocates SJA1000 netdevs, probes PeliCAN mode, assigns callbacks/clock/OCR/CDR, marks custom IRQ handling, registers devices, and updates LED state. The ISR loops over channels up to a bounded count and checks firmware registers to detect removal. Removal frees the IRQ, stops the LED timer, unregisters channels, turns LEDs and connector power off when present, unmaps IO, frees state, and disables the PCMCIA device.

## Dependencies
The file depends on PCMCIA, IO port mapping, timers, MMIO-style accessors, SocketCAN, and SJA1000 core APIs.

## Integration points
It uses `SJA1000_CUSTOM_IRQ_HANDLER` so the card-level ISR controls dispatch. LED behavior integrates with SJA1000 mode writes and netdev RX/TX byte counters. Power control uses the card EEPROM/SPI command path rather than generic regulator APIs.

## Risks
The SPI/EEPROM loops have explicit timeout bounds but power control errors are only logged. Hot unplug can occur during ISR; the firmware version presence check is the guard. The source assigns `priv->ocr = PCC_OCR` twice in channel setup, which is harmless duplication but a maintenance smell. Channel count increments only for registered channels, while LED bit positions still correspond to physical channel indexes.

## Test/build signals
Build uses `CONFIG_CAN_PEAK_PCMCIA`. Runtime signals include firmware version logging, channel registration, LED transitions on interface up/down and traffic, connector power writes, bounded ISR loops, and clean hot-remove behavior.
