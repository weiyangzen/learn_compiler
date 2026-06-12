# Research: sources/linux/sound/usb/6fire/pcm.h

## Purpose
Declares constants and runtime structures for the 6Fire PCM isochronous audio engine.

## Important APIs/data structures
Defines `PCM_N_URBS`, `PCM_N_PACKETS_PER_URB`, `PCM_MAX_PACKET_SIZE`, `struct pcm_urb`, `struct pcm_substream`, and `struct pcm_runtime`, plus lifecycle prototypes.

## Control flow
No implementation flow. The structures support paired input/output URBs, active playback/capture substreams, stream state synchronization, wait queue startup, and rate/channel packet sizing.

## Dependencies
Includes ALSA PCM, Linux mutex, and local `common.h`.

## Integration points
`pcm.c` owns the runtime; `chip.c` stores it on `sfire_chip` and calls lifecycle functions. `control.c` rate enum ordering must match `pcm.c` rate indices used in the runtime.

## Risks
Buffer sizing constants must fit all firmware endpoint packet sizes. Peer pointers must be initialized for every URB pair before streaming. `panic` and state fields are shared with callbacks and disconnect paths.

## Test/build signals
Build signal is successful `pcm.c` compilation. Runtime signal is no overrun of `PCM_N_PACKETS_PER_URB * PCM_MAX_PACKET_SIZE` buffers at 192 kHz.
