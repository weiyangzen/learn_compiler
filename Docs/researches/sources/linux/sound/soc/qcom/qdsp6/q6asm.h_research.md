# Research: sources/linux/sound/soc/qcom/qdsp6/q6asm.h

## Purpose
`q6asm.h` declares the public legacy Audio Stream Manager API used by Q6ASM front-end DAIs. It provides stream command IDs, client event IDs, performance-mode constants, codec configuration structs, and function prototypes for session lifecycle, memory mapping, stream setup, buffer IO, and media-format commands.

## Important APIs and Data Structures
The header defines `q6asm_cb`, opaque `struct audio_client`, and codec config structs for FLAC, WMA, ALAC, and APE. It declares APIs for allocating/freeing clients, opening read/write streams, running streams, sending commands, reading/writing shared-memory buffers, mapping/unmapping DSP memory, querying hardware pointer/session ID, setting PCM encoder/decoder formats, sending compressed codec format blocks, and trimming initial/trailing silence.

Constants include client command events, write-token masks, PCM mode types, session limit, `FORMAT_LINEAR_PCM`, and `ASM_LAST_BUFFER_FLAG`.

## Control Flow
This header encodes the expected lifecycle: allocate an audio client, map memory, open a read or write stream, send the relevant format block, route and run the stream, queue reads/writes, then send EOS/close, unmap memory, and free the client. The callback type is the handoff point from DSP events to DAI logic.

## Dependencies
The header includes `q6dsp-common.h` for PCM channel constants and channel-map dimensions. Implementations live in `q6asm.c`; main users are `q6asm-dai.c` and related legacy Q6 routing code.

## Integration Points
The API is consumed by ALSA component code to provide PCM and compress devices on top of APR ASM sessions. Codec configuration structs mirror UAPI compress codec fields and DSP ABI payloads.

## Risks
The API exposes raw stream IDs, command IDs, and direction indices, so callers must maintain consistent ALSA direction and ASM stream state. Codec structs are ABI-shaped; changes must match DSP firmware expectations. PCM channel constants overlap with definitions elsewhere in qdsp6 headers.

## Test and Build Signals
Build validation is prototype consistency with `q6asm.c` and inclusion by DAI code. Runtime validation is through successful use by `q6asm-dai.c` PCM/compress operations.
