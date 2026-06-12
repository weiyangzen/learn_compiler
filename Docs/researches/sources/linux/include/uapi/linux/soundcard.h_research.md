# Research: sources/linux/include/uapi/linux/soundcard.h

## Purpose
`soundcard.h` defines the Open Sound System UAPI for mixers, sequencers, MIDI, DSP, synth patches, and audio formats. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `synth_info, sbi_instrument, midi_info, seq_event_rec, synth_control, remove_sample, patch_info, sysex_info, sound_timer_info, audio_buf_info, and 8 more`; ioctl or command macros `SIOCPARM_MASK, SIOC_VOID, SIOC_OUT, SIOC_IN, SIOC_INOUT, _SIOC_SIZE, _SIOC_DIR, _SIOC_NONE, _SIOC_READ, _SIOC_WRITE`; and notable constants/attributes `SOUND_VERSION, OPEN_SOUND_SYSTEM, SNDCARD_ADLIB, SNDCARD_SB, SNDCARD_PAS, SNDCARD_GUS, SNDCARD_MPU401, SNDCARD_SB16, SNDCARD_SB16MIDI, SNDCARD_UART6850, SNDCARD_GUS16, SNDCARD_MSS, SNDCARD_PSS, SNDCARD_SSCAPE, and 476 more`.
The header exposes 491 preprocessor definitions, 18 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
applications open OSS device nodes and use SNDCTL_*/SOUND_*/MIXER_* ioctls with structs such as audio_buf_info, count_info, mixer_info, synth_info, patch_info, and seq_event_rec to configure playback/capture, mixer routing, sequencing, and sample loading. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/ioctl.h>, <endian.h>, <linux/patchkey.h>. These are the only dependencies visible in the listed source file.

## Integration points
pulls linux/ioctl.h, endian.h, and linux/patchkey.h; it is the main compatibility contract between OSS user programs, OSS emulation, and sound drivers. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
very large historical ABI with duplicated ioctl encoding helpers, endian-sensitive event records, fixed-size names, and many deprecated cards/formats; changing struct packing or command numbers would break old binaries. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/soundcard.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
