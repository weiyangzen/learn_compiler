# Research: sources/linux/drivers/siox/siox-bus-gpio.c

## Purpose
Implements a SIOX master that bit-bangs the bus over four GPIO lines: data in, data out, clock, and load.

## Important APIs/Data Structures
Uses `struct siox_gpio_ddata` for GPIO descriptors and registers a `platform_driver` named `siox-gpio`. The core transfer hook is `siox_gpio_pushpull`; probe is `siox_gpio_probe`.

## Control Flow
Probe allocates a devm-managed `siox_master`, obtains `din`, `dout`, `dclk`, and `dld` GPIOs, assigns `siox_gpio_pushpull`, sets bus number 0, and registers the master with the SIOX core. Each push/pull cycle resets output and clock, pulses load, clocks the maximum of outbound and inbound byte counts bit by bit, samples DIN before toggling DOUT/clock, stores inbound bytes, inserts optional nanosecond delays, pulses load again, and resets DOUT to a deterministic idle level.

## Dependencies
Depends on GPIO descriptor consumer APIs, platform devices, device tree matching, nanosecond delays, and SIOX core master APIs from `siox.h`.

## Integration Points
Matches device tree compatible `eckelmann,siox-gpio` and registers a SIOX master through `devm_siox_master_register`. Its `pushpull` callback is invoked by the SIOX polling thread in `siox-core.c`.

## Risks
Timing parameters are file-static defaults and comments note bus number is not auto-determined. Bit-banged GPIO timing can be inaccurate under sleepable GPIOs and scheduler latency. DOUT is logically inverted, so polarity mistakes break the bus. Only one hardcoded bus number risks conflicts if multiple GPIO masters are instantiated.

## Test/Build Signals
Build with `CONFIG_SIOX_BUS_GPIO`, GPIO descriptors, platform bus, and OF matching. Runtime tests should probe a DT node with all four GPIOs, verify waveform timing/polarity, register with SIOX core, and complete pushpull transfers for different input/output byte lengths.
