# Research: sources/linux/sound/firewire/motu/motu-command-dsp-message-parser.c

## Purpose

Parses hardware meter messages embedded in isochronous packets from MOTU models whose DSP is configured by asynchronous commands.

## Important APIs and Data Structures

Important functions are `snd_motu_command_dsp_message_parser_new()`, `snd_motu_command_dsp_message_parser_init()`, `snd_motu_command_dsp_message_parser_parse()`, and `snd_motu_command_dsp_message_parser_copy_meter()`. Internal `struct msg_parser` tracks parser state, interval, fragment assembly, value index, and the exported meter image.

## Control Flow

Initialization chooses a message interval based on sample frequency multiplier. Parsing walks packet descriptors and data blocks under a spinlock, detects the image-end marker, assembles four fragments into one 32-bit meter value, skips the final two invalid values, and restarts at image boundaries.

## Dependencies

Depends on `motu.h`, AMDTP packet descriptors, `struct snd_firewire_motu_command_dsp_meter`, and sample-frequency codes.

## Integration Points

Called from `amdtp-motu.c` for command-DSP devices; `motu-hwdep.c` copies the latest meter image to userspace via ioctl.

## Risks

The parser assumes fixed byte positions for fragments and interval-dependent valid messages. Loss, misalignment, or wrong interval can leave stale or shifted meter values until the next image-end marker.

## Test and Build Signals

Signals include parser allocation during probe, meter image updates during streaming, and successful `SNDRV_FIREWIRE_IOCTL_MOTU_COMMAND_DSP_METER` reads.
