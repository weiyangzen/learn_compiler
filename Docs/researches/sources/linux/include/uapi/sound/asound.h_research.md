# Research: sources/linux/include/uapi/sound/asound.h

## Purpose
This is the primary ALSA userspace ABI header. It defines protocol-version helpers and UAPI contracts for digital audio metadata, hwdep devices, PCM streams, raw MIDI and UMP, timers, control elements, events, and common control-name helpers.

## Important APIs and Data Structures
Global helpers include `SNDRV_PROTOCOL_VERSION`, protocol extraction macros, and `SNDRV_PROTOCOL_INCOMPATIBLE`. Digital metadata structures include `snd_aes_iec958` and `snd_cea_861_aud_if`. The hwdep ABI exports interface IDs, `snd_hwdep_info`, DSP status/image structures, and hwdep IOCTLs.

The PCM ABI includes stream/access/format/subformat/state enums, capability flags, hardware/software parameter structures, mmap status/control/sync structures, transfer structs, timestamp modes, and PCM IOCTLs for refine, params, prepare/start/stop/drain, sync pointer, status, and read/write frame transfer. Raw MIDI/UMP exports stream info, framing modes, params/status, endpoint and block info, and IOCTLs. Timer exports timer IDs, global timer controls, params/status/read-event structures, userspace-driven timer creation, and timer IOCTLs. Control exports card info, element IDs, list/info/value/TLV structures, control IOCTLs, event structures, and standard IEC958 control name macros.

## Control Flow
ALSA applications typically open a device node, query protocol version and device info, negotiate parameters, then use IOCTLs plus read/write or mmap to transfer data. PCM flow is refine hardware constraints, set hardware params, set software params, prepare, start, transfer or mmap, query status/delay, then drain/drop. Control flow is list elements, query element info, read/write values or TLVs, and optionally subscribe to control events.

## Dependencies
The header conditionally includes kernel Linux types and byteorder headers or userspace endian/ioctl headers. It depends on time-size and word-size macros for time64 and sync-pointer compatibility, and on UAPI pointer annotations for structures that contain userspace pointers.

## Integration Points
Nearly every ALSA UAPI header in this group includes or relies on `asound.h`: sequencer versioning, ASoC control-name and PCM constants, compressed offload codec params, and many hwdep device-specific headers. It is the stable bridge between libasound, direct userspace clients, ALSA core, and sound drivers.

## Risks
This is a large compatibility surface with 32-bit/64-bit time and pointer concerns. Structures containing `size_t`, `long`, `time_t`, or userspace pointers need compat handling. PCM mmap offset constants differ by time64 mode. Endian-dependent PCM format aliases must match the build target. The listed source also repeats one endian alias macro, which is not an ABI break by itself but is a useful warning under strict preprocessing.

## Test and Build Signals
Build signals include UAPI header-install tests, 32-bit and 64-bit userspace compile tests, and strict warnings for macro or type issues. Functional tests should cover PCM parameter negotiation and mmap sync pointers, rawmidi/UMP info, timer read modes including time64, control element list/read/write/TLV/event flows, and hwdep DSP-load metadata.
