# Research: sources/linux/drivers/extcon/extcon-adc-jack.c

## Purpose
This platform driver reports external connector state based on ADC readings. It is intended for analog jack designs where cable type maps to configured ADC ranges.

## Important APIs and Data Structures
`struct adc_jack_data` stores the extcon device, platform ADC conditions, IIO channel, IRQ, delayed work, and wakeup setting. Platform data supplies `cable_names`, `adc_conditions`, `consumer_channel`, IRQ flags, delay, and wakeup behavior.

## Control Flow
Probe validates platform data, allocates/registers an extcon device, counts ADC conditions until `EXTCON_NONE`, acquires an IIO channel, initializes delayed work, requests the IRQ, enables wakeup if requested, and performs initial detection. The IRQ queues delayed work; `adc_jack_handler()` reads the ADC value, sets the matching condition's extcon ID true, or clears all configured IDs if no range matches.

## Dependencies
The driver depends on IIO consumer APIs, platform data from `linux/extcon/extcon-adc-jack.h`, extcon provider APIs, interrupts, and workqueues. Kconfig requires `IIO`.

## Integration Points
It registers a platform driver named `adc-jack`. It exposes states through extcon and consumes board/platform data rather than OF parsing in this file.

## Risks
`adc_jack_probe()` dereferences platform data before checking `pdata` itself, so a device without platform data can fault. Only the first matching ADC condition is set true; overlapping ranges depend on ordering. On a matched condition, previous nonmatching cables are not explicitly cleared, so mutually exclusive condition tables must be designed carefully.

## Test and Build Signals
Build requires extcon and IIO. Runtime signals include successful extcon registration, IRQ handling, IIO raw reads, and expected extcon sysfs state changes for ADC values within and outside configured ranges.
