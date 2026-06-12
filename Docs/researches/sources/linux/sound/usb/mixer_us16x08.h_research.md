# Research: sources/linux/sound/usb/mixer_us16x08.h

## Purpose
This header defines the device-specific constants, private state structures, and creation entry point for the Tascam US-16x08 mixer quirk. It is the contract between the quirk implementation and the generic USB mixer code that needs to instantiate the controls.

## Important APIs/Data Structures
`SND_US16X08_MAX_CHANNELS` fixes the implementation at 16 input channels. Bias constants such as `SND_US16X08_FADER_BIAS`, `SND_US16X08_COMP_THRESHOLD_BIAS`, and `SND_US16X08_EQ_HIGHFREQ_BIAS` normalize hardware ranges for ALSA controls that should not expose negative or non-zero-based ranges.

`SND_US16X08_KCSET()` packs bias, step, min, and max into a `snd_kcontrol_new.private_value`; `SND_US16X08_KCBIAS()`, `SND_US16X08_KCSTEP()`, `SND_US16X08_KCMIN()`, and `SND_US16X08_KCMAX()` unpack those fields in callbacks. Control IDs such as `SND_US16X08_ID_FADER`, `SND_US16X08_ID_PAN`, `SND_US16X08_ID_EQ*`, and `SND_US16X08_ID_COMP_*` map ALSA controls to hardware command IDs.

`struct snd_us16x08_eq_store` stores four EQ bands, four EQ parameters, and sixteen channels. `struct snd_us16x08_comp_store` stores six compressor parameters across sixteen channels. `struct snd_us16x08_meter_store` tracks channel/master/compressor levels plus the compressor polling cursor and a pointer to the compressor store.

## Control Flow
The header has no executable flow, but it defines the values that drive control creation and callback behavior in `mixer_us16x08.c`. The packed `private_value` macros are used when defining `snd_kcontrol_new` templates, then decoded in info and put callbacks for range validation and hardware value conversion. The meter byte macros `MUA*`, `MUB*`, and `MUC*` index into fixed-size response records.

## Dependencies
The structs reference ALSA and USB mixer types such as `struct snd_kcontrol_new` and `struct usb_mixer_interface`, which are supplied by the including implementation path. It relies on Linux integer aliases such as `u8`.

## Integration Points
The only exported symbol declared here is `snd_us16x08_controls_create(struct usb_mixer_interface *mixer)`. Other USB audio mixer code can include this header to create the US-16x08-specific controls for the appropriate interface.

## Risks
The packed `private_value` format allocates only eight bits per field, so future ranges larger than `0xff` would not fit. The EQ and compressor index macros assume IDs remain in the current encoded layout. Meter parsing macros encode a fixed 10-byte record stride plus fixed field offsets, making them tightly coupled to the device response format.

## Test/Build Signals
A build signal is successful inclusion from `mixer_us16x08.c` with no missing type or macro definitions. Runtime validation is indirect: all US-16x08 controls should expose the expected min/max/step, and EQ/compressor/meter operations should index the private stores without out-of-bounds access under KASAN or similar instrumentation.
