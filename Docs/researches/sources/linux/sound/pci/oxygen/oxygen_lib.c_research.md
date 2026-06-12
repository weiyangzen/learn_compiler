# Research: sources/linux/sound/pci/oxygen/oxygen_lib.c

## Purpose
This file is the common PCI, interrupt, initialization, proc, power-management, and shutdown library for Oxygen-family ALSA drivers. Board modules call `oxygen_pci_probe()` and supply a model resolver.

## Important APIs/Data Structures
Public APIs are `oxygen_pci_probe()`, `oxygen_pci_pm`, and `oxygen_pci_shutdown()`. Important internals are `oxygen_interrupt()`, `oxygen_init()`, EEPROM model lookup/restoration helpers, PCIe bridge tuning, proc dump support, suspend/resume restore bitmaps, and `oxygen_card_free()`.

## Control Flow
Probe allocates an ALSA card with embedded `struct oxygen`, enables PCI I/O, validates BAR0, searches/restores EEPROM identity, asks the caller for a model, allocates model data, initializes hardware, calls the model init callback, installs IRQ, creates PCMs and mixer controls, optionally creates MPU401 MIDI, enables interrupts, and registers the card. Interrupt handling clears/masks source bits, reports PCM period elapsed events, schedules SPDIF/GPIO work, dispatches MIDI/UART, and wakes AC'97 waiters. Suspend disables interrupts/DMA, flushes work, and resume restores selected saved registers and AC'97 state before model resume.

## Dependencies
It depends on ALSA card/PCM/control/info/MPU401 APIs, Linux PCI/IRQ/PM APIs, `oxygen_io.c`, `oxygen_pcm.c`, `oxygen_mixer.c`, `cm9780.h`, and model callbacks from board files.

## Integration Points
This library is the entry point shared by `oxygen.c`, `se6x.c`, and `virtuoso.c`. It bridges PCI detection, ALSA object creation, hardware programming, workqueues, and model-specific policy.

## Risks
The snapshot shows duplicated text in `oxygen_search_pci_id()`, a likely compile risk. Runtime risks include race-sensitive interrupt mask handling, unreliable AC'97 hardware, EEPROM mutation side effects, and incomplete restore bitmaps if new registers are added without PM updates.

## Test/Build Signals
Build signals include successful linking of dependent driver modules against exported symbols. Runtime signals include successful card registration, useful `/proc` register dump, no IRQ storms, working period interrupts, and clean suspend/resume.
