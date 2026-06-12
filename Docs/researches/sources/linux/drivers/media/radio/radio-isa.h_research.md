# Research: sources/linux/drivers/media/radio/radio-isa.h

## Purpose
This header declares the shared framework used by legacy ISA radio-card drivers. It lets board-specific drivers implement hardware callbacks while the framework supplies V4L2 registration, controls, tuner ioctls, and ISA/PNP glue.

## Important APIs/data structures
`struct radio_isa_card` stores common per-card V4L2 state, controls, I/O port, stereo flag, and current frequency. `struct radio_isa_ops` defines board callbacks for allocation, probing, init, mute/volume, frequency, stereo, rx subchannels, and signal. `struct radio_isa_driver` wraps `isa_driver`, optional `pnp_driver`, module parameter arrays, probe policy, allowed ports, region size, card name, stereo support, and max volume.

## Control flow
Board drivers fill `radio_isa_ops` and `radio_isa_driver`, then register the embedded ISA driver. The framework callbacks declared here are called by the ISA/PNP bus layers.

## Dependencies
The header depends on ISA, PNP, V4L2 device/control types, and `videodev2.h`. Consumers require `HAS_IOPORT` at build/runtime.

## Integration points
`radio-isa.c` implements the declarations. Listed board drivers such as AimsLab, Aztech, and GemTek provide ops and driver descriptors.

## Risks
Callbacks run under the framework’s assumptions: `s_frequency` must accept clamped V4L2 low-frequency units, `s_mute_volume` must tolerate remove-time muting, and optional probe routines must avoid unsafe I/O side effects.

## Test/build signals
Build signals are clean compilation of `radio-isa.o` and any board driver selecting `RADIO_ISA`. Runtime signals include V4L2 radio node creation, correct querycap/tuner ioctls, and clean resource release.
