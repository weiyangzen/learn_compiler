# Research: sources/linux/drivers/media/pci/saa7164/saa7164-reg.h

## Purpose
This header defines firmware result codes, command flags, MMIO register offsets, descriptor subtype constants, format identifiers, state-transition values, and firmware control selectors used across the SAA7164 driver.

## Important APIs/data structures
- Result codes include `SAA_OK`, timeout/busy/read/overflow/empty states, and "already started/stopped" conditions.
- PVC command and response flags define firmware command ring semantics.
- Boot and firmware registers include `SAA_DEVICE_VERSION`, download/data-ready flags, bootloader error flags, second-stage offsets, system status, and download windows.
- Descriptor constants identify hardware/interface descriptors, terminals, tuner, encoder, extension, IR, DRM, and format descriptors.
- Streaming state constants define `SAA_DMASTATE_STOP`, `ACQUIRE`, `PAUSE`, and `RUN`.
- Control selectors cover mux, tuner standard, video processing controls, audio controls, encoder profile/format/bitrate/GOP/aspect/audio bitrate, and debug commands.

## Control flow
This file has no executable control flow. It provides the numeric protocol shared by firmware boot code, command/API helpers, descriptor parsing, encoder/VBI/DVB transition functions, and MMIO reads/writes.

## Dependencies
The header is included by `saa7164.h`, which makes these constants available to all SAA7164 source files. Values must match the SAA7164 firmware and hardware ABI; the code treats many of them as wire-format constants rather than Linux-internal enumerations.

## Integration points
`saa7164-fw.c` uses firmware version, boot flags, download offsets, and block sizes. `saa7164-core.c` reads firmware status and descriptor registers. `saa7164-dvb.c`, `saa7164-encoder.c`, and `saa7164-vbi.c` use state transition constants. API and command code outside this work item use command IDs, selectors, and descriptor types to build firmware messages.

## Risks
Constants are duplicated in a few places, such as `SET_DEBUG_LEVEL_CONTROL`, which increases drift risk. Result codes are positive firmware codes rather than Linux `-errno`, and comments note a TODO to retest negative errors; callers must convert carefully. Incorrect register offsets or descriptor subtype values can break boot, descriptor parsing, or streaming in ways that are hard to diagnose.

## Test/build signals
Build failures would appear as missing constants in any SAA7164 file. Runtime validation is indirect: firmware download handshakes, descriptor parsing, API calls, and state transitions must succeed. Logs containing unknown boot flags, invalid command responses, or transition return codes often point back to this protocol layer.
