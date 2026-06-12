# Research: sources/linux/drivers/media/dvb-frontends/as102_fe_types.h

## Purpose
This header defines AS10x firmware-facing constants and packed data structures used by the AS102 frontend wrapper.

## Important APIs/data structures
- Constants encode bandwidth, hierarchy priority, constellation, hierarchy, interleaving, code rates, guard intervals, transmission modes, tune states, PID filter types, and context IDs.
- `struct as10x_tps` reports transmission-parameter signaling.
- `struct as10x_tune_args` carries tune requests to firmware.
- `struct as10x_tune_status` reports tune state, signal strength, PER, and BER.
- `struct as10x_demod_stats` reports frames, bad frames, Reed-Solomon fixes, MER, and stats state.
- Additional packed structs model TS filters and generic register access.

## Control flow
The header has no executable control flow. `as102_fe.c` converts Linux DVB enums to and from these firmware constants before calling parent-supplied transport callbacks.

## Dependencies
It relies on fixed-width integer types and `__packed` layout semantics. The packed layout is important because these structures represent firmware command payloads rather than ordinary in-kernel structs.

## Integration points
The AS102 frontend wrapper and underlying AS102 command transport share these types. Any firmware protocol change must be reflected here and in the callback implementations that serialize or deserialize the structures.

## Risks
Changing field order, width, or packing would break the device command ABI. The constants include unknown values such as `0xff`; callers need to handle them without assuming a valid DVB enum exists.

## Test/build signals
Build signal is successful inclusion by AS102 frontend and transport code. Runtime signal is firmware returning coherent TPS/status/stat structures that `as102_fe.c` can map to DVB properties and statistics.
