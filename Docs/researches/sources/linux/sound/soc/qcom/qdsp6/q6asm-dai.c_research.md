# Research: sources/linux/sound/soc/qcom/qdsp6/q6asm-dai.c

## Purpose
`q6asm-dai.c` implements the legacy Q6ASM front-end ASoC DAI component for PCM and compressed streams. It bridges ALSA FE operations to the APR Audio Stream Manager client API, sets up Q6 routing, maps DMA buffers to the DSP, sends codec/media format commands, and handles period/drain events.

## Important APIs and Data Structures
`struct q6asm_dai_rtd` is per-stream runtime state: ALSA stream pointers, DMA buffer, physical address with optional SID, period accounting, bytes sent/received/copied, stream IDs, session ID, codec metadata, Q6ASM audio client, and drain/gapless state. `struct q6asm_dai_data` stores generated DAI drivers, DAI count, and optional IOMMU SID.

The component `q6asm_fe_dai_component` provides PCM ops and compress ops. The file defines eight `MultiMedia` FE DAI templates with `Q6ASM_FEDAI_DRIVER()`, parses DT child nodes to select direction/compress capability, and uses `q6asm_*` APIs for stream commands.

## Control Flow
PCM `.open` allocates runtime state, creates a Q6ASM audio client, applies hardware constraints, and records DMA physical address. `.prepare` maps memory, opens write or read stream, registers routing with `q6routing_stream_open()`, sends PCM media format or capture encoder config, and prequeues capture reads. Playback `.ack` queues writes for newly available ALSA periods. `.trigger` runs, sends EOS, or pauses the ASM stream. `.close` closes the ASM stream, unmaps memory, frees the audio client, and closes routing.

Compressed `.open` creates an audio client and coherent DMA buffer. `.set_params` opens a write stream with codec ID/profile, opens routing, sends codec-specific format blocks, maps memory, and marks running. `.copy` moves user bytes into a circular DMA buffer and starts writes when the DSP has no in-flight data. `compress_event_handler()` reacts to run, write-done, EOS, drain, partial drain, and next-track state changes, including toggling stream IDs for gapless playback.

## Dependencies
The file depends on ALSA PCM/compress APIs, ASoC component and DAPM APIs, DMA mapping, DT parsing, `q6asm.h`, `q6routing.h`, and QDSP errno definitions. Codec structs come from UAPI sound compress headers.

## Integration Points
It registers as platform driver `q6asm-dai` for compatible `qcom,q6asm-dais`. Machine DT child nodes select which MultiMedia DAIs exist, their directions, and whether they are compress DAIs. It integrates with the legacy Q6ASM service in `q6asm.c` and routing/session management through `q6routing_stream_open()` and `q6routing_stream_close()`.

## Risks
Routing, memory mapping, and audio-client lifetime must unwind consistently on errors. Several error paths free or null the audio client, so later close paths depend on state checks. Compression gapless logic is sensitive to byte alignment, next-track flags, and EOS callbacks. `q6asm_dai_hw_params()` has no explicit default error for unsupported formats in the visible code. The source contains duplicated assignments and duplicated `alac_cfg.frame_length`, indicating minor hygiene issues.

## Test and Build Signals
Build signals include successful DT parser compilation, component registration, and link resolution for q6routing and q6asm symbols. Runtime signals include working PCM period callbacks, capture read requeueing, routing open/close logs, DSP format command success, compress codec setup for MP3/FLAC/WMA/ALAC/APE, and correct drain/partial-drain notifications.
