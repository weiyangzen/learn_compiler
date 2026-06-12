# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_tuner.h

## Purpose
This header defines the platform configuration contract for the vidtv virtual tuner.

## Important APIs/Data Structures
- `NUM_VALID_TUNER_FREQS` fixes the number of valid-frequency slots per delivery family.
- `struct vidtv_tuner_config` carries the DVB frontend pointer, frequency shift tolerance, mock power-up and tune delays, and valid frequency arrays for DVB-T/T2, DVB-S/S2, and DVB-C.

## Control Flow
Bridge or setup code fills `vidtv_tuner_config` before the I2C tuner is probed. The tuner copies this configuration, uses it during init/tune/signal queries, and exposes results through DVB frontend tuner operations.

## Dependencies
The header includes Linux types and `media/dvb_frontend.h` for `struct dvb_frontend`. The implementation relies on the arrays being zero-terminated or fully populated within the fixed size.

## Integration Points
This header is shared between vidtv bridge setup and `vidtv_tuner.c`. It is the only local input used by the tuner to know which frequencies should lock and how much simulated delay/shift tolerance to apply.

## Risks
Fixed-size arrays limit the number of simulated valid channels. Missing frontend pointers or uninitialized arrays can break probe or make all tuning fail. Frequency units must match DVB frontend expectations in hertz.

## Test/Build Signals
Compilation validates the config shape used by bridge and tuner. Runtime signals include the tuner locking only on configured frequencies and honoring configured power-up/tuning delay values.
