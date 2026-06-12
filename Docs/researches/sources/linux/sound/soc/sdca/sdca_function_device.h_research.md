# Research: sources/linux/sound/soc/sdca/sdca_function_device.h

## Purpose
This internal header defines the auxiliary-device wrapper used to expose each SDCA function on a SoundWire device as an independent Linux auxiliary device.

## Important APIs/Data Structures
`struct sdca_dev` contains an `auxiliary_device` and its associated `sdca_function_data`. `auxiliary_dev_to_sdca_dev()` converts from auxiliary device pointer to the wrapper.

## Control Flow
The header has no executable flow. `sdca_function_device.c` allocates this wrapper and class-function drivers later retrieve their function data through auxiliary-device binding.

## Dependencies
It relies on `struct auxiliary_device` and `struct sdca_function_data` being available to including C files.

## Integration Points
The wrapper is central to the split between device discovery and per-function ASoC component registration. It stores the parsed function data alongside the child device identity.

## Risks
Lifetime is tied to auxiliary-device release. Consumers must not retain pointers after unregister/uninit.

## Test/Build Signals
Compile coverage plus successful auxiliary probe/remove cycles validate the header contract.
