# Research: sources/linux/drivers/extcon/extcon-max14577.c

## Purpose
This platform driver handles the MUIC block in Maxim MAX14577 and MAX77836 MFD devices. It detects charger and accessory types, switches internal USB/UART paths, and reports extcon states for USB, charger variants, and jig cables.

## Important APIs and Data Structures
`struct max14577_muic_info` stores the parent MFD, extcon device, previous ADC/charger states, status bytes, IRQ table, pending IRQ class flags, work items, mutex, and default USB/UART paths. Device-specific IRQ tables support MAX14577 and MAX77836. Cable grouping enums separate ADC accessory detection from charger detection.

## Control Flow
Probe allocates state, selects the IRQ table based on parent device type, maps regmap IRQs to virtual IRQs, requests threaded IRQs, allocates/registers extcon, sets default paths, optionally sets UART path early for attached JIG UART, reads device ID, configures ADC debounce, and schedules delayed initial detection. IRQ handlers classify IRQs as ADC or charger events and schedule work. Work reads status registers under mutex and dispatches ADC and/or charger handlers.

ADC handling recognizes factory USB/UART jig cables and logs unsupported accessory ADC codes. Charger handling maps USB, DCP, CDP, slow, and fast charger types to extcon states and sets the USB path for USB chargers.

## Dependencies
The file depends on the MAX14577 MFD core/private headers, regmap IRQ support, extcon provider APIs, workqueues, mutexes, and platform-device binding.

## Integration Points
It binds to platform IDs `max14577-muic` and `max77836-muic` and OF compatibles for both devices. It consumes regmap and IRQ-domain data created by the parent MFD.

## Risks
Delayed initial detection waits 17 seconds by default, so early users may see unknown connector state. Unsupported accessory ADC values return errors after logging but are not converted to extcon states. Correct IRQ classification depends on matching parent device type and IRQ table entries.

## Test and Build Signals
Build requires `MFD_MAX14577`, extcon, IRQ domain, and regmap I2C. Runtime signals include successful virtual IRQ mapping, device ID log, extcon state changes for charger/JIG events, and delayed initial cable detection after boot.
