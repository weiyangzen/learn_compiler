# Research: sources/linux/sound/pci/echoaudio/echoaudio_dsp.h

## Purpose
This header defines the DSP register, vector-command, clock, audio-format, MIDI, ASIC, and communication-page contracts used by the Echoaudio PCI driver family. It is not a normal public API header; it is the compile-time hardware contract consumed by board-specific modules that include shared C implementation files.

## Important APIs/Data Structures
The most important data structure is `struct comm_page`, a fixed-offset shared-memory page exchanged with DSP firmware. It contains command masks, audio formats, scatter-gather page addresses, DMA positions, meter data, input/output gains, monitor and vmixer arrays, MIDI buffers, clock status, control registers, and flags. `struct sg_entry` describes DSP-readable scatter-gather entries. Important constants include `CHI32_*` register offsets/status bits, `DSP_FNC_*` loader commands, `DSP_VC_*` vector commands, `DSP_AUDIOFORM_*` format encodings, `GML_*`, `MIA_*`, `LAYLA24_*`, and MIDI parser states.

## Control Flow
The header controls compilation by selecting family-specific values from `ECHOGALS_FAMILY`, `ECHO24_FAMILY`, `ECHO3G_FAMILY`, or `INDIGO_FAMILY`. Those choices affect `DSP_56361`, read timeouts, vector command values, and clock semantics. Runtime code writes fields in `struct comm_page`, then sends the corresponding `DSP_VC_*` vector so firmware reads the changed fields.

## Dependencies
The file depends on a board wrapper defining exactly one family macro before inclusion. The fixed-width endian types such as `__le32`, `__le16`, and `s8` are provided by kernel headers included before or around it. Feature macros in board files decide which constants and shared functions are meaningful for a given card.

## Integration Points
`echoaudio_dsp.c`, board-specific `*_dsp.c` files, `echoaudio_gml.c`, and `midi.c` all use these definitions. Firmware images must implement the same command IDs and `comm_page` byte offsets. ALSA-facing PCM, mixer, MIDI, and clock controls indirectly depend on these values through the common driver layer.

## Risks
Changing `struct comm_page` layout or any vector/register value can break firmware communication. The family macro branches mean a change may build for one board but fail or misbehave for another. Some constants are reused across card families with subtly different behavior, especially clock and digital-mode bits.

## Test/Build Signals
The strongest build signal is successful compilation of every board module that includes the shared code under different macro combinations. Runtime validation requires firmware loading, DSP handshakes, meter updates, PCM DMA, MIDI, and clock/digital-mode changes on real or emulated hardware.
