# Research: sources/linux/include/linux/leds-expresswire.h

## Purpose
`leds-expresswire.h` declares a shared helper interface for Kinetic ExpressWire LED control, a protocol that sends data by pulsing a control GPIO.

## Important APIs/Data Structures
`struct expresswire_timing` stores all protocol timing intervals: power-off, detect delay, detect pulse, data start, end-of-data low/high, and short/long bit timings. `struct expresswire_common_props` carries the control GPIO descriptor and timing table. Public functions are `expresswire_power_off()`, `expresswire_enable()`, and `expresswire_write_u8()`.

## Control Flow
Drivers initialize common properties, call enable to perform the detection/start sequence, write byte values by timed GPIO pulses, and power off by holding the line according to timing rules. The detailed pulse sequencing is implemented outside the header.

## Dependencies
It includes `linux/types.h` and forward-declares `struct gpio_desc`. Implementations depend on GPIO descriptor APIs and delay helpers.

## Integration Points
Known users include KTD2692 and KTD2801 style LED drivers that share the ExpressWire protocol but differ in registers or LED behavior.

## Risks
Timing values are protocol-critical; too-short or too-long pulses can cause wrong brightness/current values. GPIO polarity and sleepability constraints must match the implementation context. Shared helpers must not assume chip-specific byte meanings.

## Test/Build Signals
Build with ExpressWire-using LED drivers. Runtime signals include oscilloscope- or hardware-observed pulse timing, enable detection, byte-write correctness, and power-off behavior.
