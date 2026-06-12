# Research: sources/linux/drivers/iio/frequency/admfm2000.c

## Purpose
This file implements a platform IIO driver for the Analog Devices ADMFM2000 dual microwave down converter. It controls channel routing mode and digital step attenuation entirely through GPIOs, exposing hardware gain per channel.

## Important APIs and Data Structures
`struct admfm2000_state` stores a mutex, per-channel switch GPIO arrays, per-channel five-bit DSA GPIO arrays, and cached gain words. `admfm2000_mode()` drives mixer/direct-IF switch GPIOs, and `admfm2000_attenuation()` drives the DSA GPIO bits.

## Control Flow
Probe allocates the IIO device, initializes two output voltage channels, sets default gain cache values, initializes the mutex, parses child firmware nodes, configures switch and attenuation GPIOs for each channel, applies the requested mode, and registers the IIO device. Raw gain writes convert IIO dB values to millidecibel gain, range-check 0 to -31 dB, compute the inverted attenuation bit pattern, drive GPIOs, and cache it. Reads convert the cached pattern back to an IIO integer-plus-micro dB value.

## Dependencies
The driver depends on platform devices, firmware child nodes, GPIO descriptor arrays via `devm_fwnode_gpiod_get_index()`, IIO core, and mutexes.

## Integration Points
The OF compatible is `adi,admfm2000`. Each child node must provide `reg`, switch GPIOs, attenuation GPIOs, and optional `adi,mixer-mode`; absence of the property selects direct IF mode. Userspace sees two output voltage channels with `hardwaregain`.

## Risks
The default gain constant is an inverted bit pattern, not a direct millidecibel value. `admfm2000_mode()` loops over two GPIOs but uses channel-dependent values that can be confusing when changing routing logic. Missing or malformed child nodes leave GPIO arrays unavailable and abort probe.

## Test/Build Signals
Build requires GPIOLIB and IIO. Runtime checks include two valid child nodes, all switch and attenuation GPIOs acquired, mixer/direct IF mode application, hardwaregain writes at 0 dB and -31 dB, and readback conversion to `IIO_VAL_INT_PLUS_MICRO_DB`.
