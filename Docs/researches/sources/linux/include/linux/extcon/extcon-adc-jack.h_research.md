# Research: sources/linux/include/linux/extcon/extcon-adc-jack.h

## Purpose
Defines platform data for the ADC-based analog jack extcon driver.

## Important APIs/Data Structures
`struct adc_jack_cond` maps an extcon connector ID to an inclusive ADC value range. `struct adc_jack_pdata` provides device name, IIO consumer channel name, supported cable IDs, ADC conditions, IRQ flags, delayed handling time, and wakeup-source behavior.

## Control Flow
The driver reads an ADC value after an IRQ, optionally delayed by `handling_delay_ms`, finds the first matching `adc_jack_cond`, and reports that connector state through extcon. If no condition matches, no-cable state is implied.

## Dependencies
Includes `linux/module.h` and `linux/extcon.h`.

## Integration Points
Integrates board/platform data, ADC/IIO channel naming, IRQ handling, wakeup, and extcon state reporting for analog jack detection.

## Risks
The comments mention a terminating state concept but the structure field is `id`; platform data must follow the driver's expected terminator convention. Overlapping ADC ranges can make detection order-dependent.

## Test/Build Signals
Signals include ADC jack driver builds, platform data parsing, IRQ-triggered ADC reads, range-to-extcon mapping tests, and wakeup-source behavior.
