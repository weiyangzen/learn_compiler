# Research: sources/linux/sound/soc/qcom/qdsp6/q6asm.c

## Purpose
`q6asm.c` implements the legacy APR Audio Stream Manager service client layer. It allocates ASM sessions, maps/unmaps shared memory, opens read/write streams, sends PCM and compressed media-format blocks, issues run/pause/flush/EOS/close commands, queues shared-memory read/write buffers, and dispatches DSP callbacks back to ALSA-facing clients.

## Important APIs and Data Structures
Important exported APIs include `q6asm_audio_client_alloc()`, `q6asm_audio_client_free()`, `q6asm_open_write()`, `q6asm_open_read()`, `q6asm_run()`, `q6asm_run_nowait()`, `q6asm_cmd()`, `q6asm_cmd_nowait()`, `q6asm_map_memory_regions()`, `q6asm_unmap_memory_regions()`, `q6asm_write_async()`, `q6asm_read()`, format-block helpers for PCM/FLAC/WMA/ALAC/APE, silence trimming helpers, and `q6asm_get_hw_pointer()`.

`struct q6asm` owns the APR device, mem wait queue, session table, and spinlock. `struct audio_client` is a refcounted session with callback, command lock, port buffer data, result wait, perf mode, and stream IO mode. `struct audio_port_data` tracks per-direction buffers, mem map handle, DSP buffer index, and hardware pointer.

## Control Flow
Probe allocates `struct q6asm`, queries q6core service info, initializes waits/locks, and populates child platform devices. `q6asm_audio_client_alloc()` reserves a session slot and initializes a sync-IO audio client.

Memory mapping allocates a contiguous buffer-fragment table, sends `ASM_CMD_SHARED_MEM_MAP_REGIONS`, and stores the returned handle in the callback. Open-write and open-read commands select DSP media format IDs and endpoint modes. Media-format helpers package codec-specific structures and wait for command completion. Run and command helpers build APR packets with session/stream ports and either wait or send asynchronously.

`q6asm_write_async()` and `q6asm_read()` choose the current period buffer, encode the period index into the APR token, fill physical address, mem-map handle, length, timestamps, and flags, then advance the DSP ring index. `q6asm_srvc_callback()` distinguishes service-level memory responses from stream-level session responses; `q6asm_stream_callback()` translates DSP events into client callback event IDs, validates completion addresses, updates hardware pointers, and wakes waiters.

## Dependencies
The file depends on APR transport, q6core service API lookup, QDSP errno constants, channel mapping from `q6dsp-common.c`, Linux wait/mutex/spinlock/kref primitives, and UAPI sound codec/compress constants.

## Integration Points
The APR driver matches `qcom,q6asm`. `q6asm-dai.c` consumes the exported session, memory, stream, command, and media-format APIs. Q6 routing uses the session IDs returned by `q6asm_get_session_id()` to connect FE streams to downstream paths.

## Risks
Session lookup and callback dispatch are asynchronous and rely on krefs to avoid use-after-free after userspace closes streams. Buffer completion validation assumes APR tokens are valid period indices. Memory unmap uses `port->buf[dir].phys` in the visible code rather than the final buffer index variable, which deserves audit even though the address is not used in the unmap payload. Source artifacts include duplicated error logging and an extra brace near the WMA v10 helper in the viewed file; build results determine whether these are present in the exact checked source.

## Test and Build Signals
Build signals include APR driver registration and exported symbol resolution for `q6asm-dai.c`. Runtime signals are successful shared memory map/unmap responses, stream open/format/run responses, period callbacks for write/read completions, no completion address mismatches, no command timeouts, and correct session cleanup on close.
