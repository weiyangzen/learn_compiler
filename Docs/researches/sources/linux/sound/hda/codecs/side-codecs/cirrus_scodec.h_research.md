# Research: sources/linux/sound/hda/codecs/side-codecs/cirrus_scodec.h

## Purpose
This header declares the public interface for the Cirrus HDA side-codec helper library.

## Important APIs/Data Structures
The single API is `cirrus_scodec_get_speaker_id(struct device *dev, int amp_index, int num_amps, int fixed_gpio_id)`. The header intentionally declares no local structures; callers pass a Linux `struct device` and amplifier indexing information.

## Control Flow
Consumers include this header, call the speaker-ID helper during probe or property parsing, and use the returned integer or negative errno to choose side-codec configuration. The implementation lives in `cirrus_scodec.c`.

## Dependencies
The declaration uses `struct device` without including a device header directly, so including files must already have or obtain an appropriate forward declaration or include path from Linux headers.

## Integration Points
This header is shared between the helper implementation and tests, and it is expected to be included by Cirrus HDA side-codec drivers that need speaker-ID GPIO parsing. The exported implementation is namespaced as `SND_HDA_CIRRUS_SCODEC`.

## Risks
Because the API contract is compact, misuse is mostly parameter-related: callers must pass a valid device, valid amplifier index, and nonzero amplifier count, and must interpret negative errno results rather than treating them as IDs.

## Test/Build Signals
Build signals include successful inclusion by `cirrus_scodec.c` and `cirrus_scodec_test.c`. Runtime/test signals are provided by KUnit tests of the implementation.
