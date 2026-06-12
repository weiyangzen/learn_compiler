# Research: sources/linux/sound/usb/hiface/pcm.h

## Purpose
`pcm.h` exposes the hiFace PCM initialization and abort hooks to the USB probe/disconnect code.

## Important APIs/data structures
It forward-declares `struct hiface_chip` and declares `hiface_pcm_init(struct hiface_chip *chip, u8 extra_freq)` and `hiface_pcm_abort(struct hiface_chip *chip)`.

## Control flow
There is no executable flow. Probe calls init after card creation, and disconnect calls abort before freeing the ALSA card.

## Dependencies
The header relies on the local chip type and the `u8` integer type being available from included kernel headers in users.

## Integration points
`chip.c` is the main consumer. `pcm.c` provides the implementation and owns `chip->pcm`.

## Risks
`extra_freq` changes the exposed rate constraint set, so probe quirks must pass the correct value. Abort may be called during disconnect with active users and must tolerate partially initialized state.

## Test/build signals
Compilation catches signature mismatch between chip and PCM layers. Runtime validation is through probe success and clean disconnect of active streams.
