# Research: sources/linux/drivers/extcon/extcon-max77693.c

## Purpose
This platform driver supports the MUIC block in Maxim MAX77693 PMICs. It detects USB, chargers, MHL, docks, JIG cables, and dock button presses; configures internal switch paths; reports connector states through extcon; and registers an input device for dock keys.

## Important APIs and Data Structures
`struct max77693_muic_info` stores the parent MFD, MUIC regmap, extcon device, prior ADC/ground/charger/button states, status bytes, IRQ work, mutex, delayed initial detection work, dock input device, and default USB/UART paths. `muic_irqs[]` maps MAX77693 MUIC IRQ identifiers to names and virtual IRQs. Accessory enums encode raw ADC and composed ground-cable types.

## Control Flow
Probe ensures the MUIC regmap exists, allocates/registers the dock input device, initializes mutex and managed IRQ work, maps all MUIC regmap IRQs to virtual IRQs, requests threaded IRQs, allocates/registers extcon, writes platform or default initialization registers, applies platform USB/UART path and delay settings, sets UART path early for attached JIG UART, reads MUIC ID, sets ADC debounce, and queues delayed initial cable detection.

The IRQ handler records the IRQ and schedules work. Work reads status registers and dispatches based on IRQ class: ADC events handle host/MHL/dock/JIG/button accessories, while charger events handle USB, DCP, CDP, Apple slow/fast chargers, and compound dock/MHL charging cases. Handlers update switch paths, extcon states, and dock key input events.

## Dependencies
The driver depends on MAX77693 MFD/common/private headers, regmap and regmap IRQ, extcon provider APIs, input subsystem, workqueues, mutexes, and optional platform data for MUIC initialization.

## Integration Points
It binds to OF compatible `maxim,max77693-muic` and platform alias `max77693-muic`. It consumes parent MFD `regmap_muic`, `i2c_muic`, and `irq_data_muic`; publishes extcon states for USB/charger/MHL/JIG/dock; and exposes input events on `max77693-muic/dock`.

## Risks
The delayed initial detection defaults to 20 seconds, leaving a long period before initial extcon notification. The global static IRQ table stores virtual IRQs and could be problematic if multiple devices existed. Complex compound accessory logic depends on exact ADC, VBVolt, ADC1K, and ADCLow interpretation; regressions can misclassify docks or MHL charging cases.

## Test and Build Signals
Build requires `MFD_MAX77693`, `INPUT`, extcon, IRQ domain, and regmap I2C. Runtime signals include successful dock input registration, MUIC ID log, virtual IRQ registration, delayed initial cable detection, extcon state changes for USB/charger/MHL/dock/JIG cases, and input key events for supported dock buttons.
