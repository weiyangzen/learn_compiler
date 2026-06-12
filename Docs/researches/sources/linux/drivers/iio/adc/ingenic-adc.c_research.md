# Research: sources/linux/drivers/iio/adc/ingenic-adc.c

## Purpose
This platform driver supports Ingenic JZ47xx ADC blocks for AUX, battery, and touchscreen-related voltage channels. It provides direct reads for AUX and battery channels and software buffered touchscreen capture for supported SoCs.

## Important APIs and Data Structures
`struct ingenic_adc_soc_data` captures SoC-specific voltage references, available raw/scale values, feature flags, channel tables, and optional clock-divider initialization. `struct ingenic_adc` stores MMIO base, clock, global and AUX mutexes, SoC data, and battery reference mode state. Channel tables cover JZ4725B/JZ4740, JZ4760, and JZ4770 variants.

## Control Flow
Probe selects SoC data, requests IRQ, maps registers, prepares and temporarily enables the ADC clock, initializes dividers where available, puts hardware in a passive state, configures optional internal battery divider use, then registers IIO with direct and software-buffer modes. Direct raw reads enable the clock, serialize AUX selection, configure AUX mode if needed, trigger the selected engine, poll until hardware clears the engine bit, then read AUX or battery data registers. Buffer enable configures touchscreen sampling registers, command sequences based on the active scan mask, unmasks touch IRQs, and enables the touchscreen engine. The IRQ reads touch data groups and pushes them into the buffer.

## Dependencies
The driver depends on platform MMIO/IRQ resources, clocks, IIO buffer support, firmware matching/properties, dt-bindings channel IDs, read/poll helpers, and mutexes.

## Integration Points
OF compatibles include `ingenic,jz4725b-adc`, `ingenic,jz4740-adc`, `ingenic,jz4760-adc`, `ingenic,jz4760b-adc`, and `ingenic,jz4770-adc`. `fwnode_xlate` maps consumer channel IDs to IIO channel indices. Battery scale can be writable on SoCs with selectable high/low reference mode.

## Risks
The ADC has shared state between AUX, battery, and touchscreen engines; locking is split between global and AUX locks to avoid conflicts. `ingenic_adc_capture()` temporarily disables `CMD_SEL` to avoid wrong VBAT readings. The direct-read switch for AUX channel selection relies on valid channel IDs from channel tables. Buffer mode modifies touch operation bits and must cleanly restore passive state.

## Test and Build Signals
Build requires IIO buffer, platform, clock, IRQ, OF/property, and Ingenic ADC dt-bindings. Runtime validation should test each compatible's channel table, AUX and battery raw/scale reads, writable battery scale where supported, touchscreen buffered capture, and cleanup after buffer disable.
