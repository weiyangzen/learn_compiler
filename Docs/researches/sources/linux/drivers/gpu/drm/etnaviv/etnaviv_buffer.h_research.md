# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_buffer.h

## Purpose
This header provides inline command emission helpers for Etnaviv command buffers. It abstracts common front-end packet encodings for state loads, waits, links, stalls, semaphores, and command termination.

## Important APIs/Data Structures
The inline APIs are `OUT`, `CMD_LOAD_STATE`, `CMD_LOAD_STATES_START`, `CMD_END`, `CMD_WAIT`, `CMD_LINK`, `CMD_STALL`, and `CMD_SEM`. They operate on `struct etnaviv_cmdbuf`, especially `vaddr`, `size`, and `user_size`, and use generated macros from `cmdstream.xml.h`, `common.xml.h`, and state headers.

## Control Flow
Each helper aligns `user_size` to the command stream's 64-bit boundary when required, emits one or more 32-bit words with `OUT`, and advances `user_size`. `OUT` asserts the write remains within `buffer->size`. `CMD_SEM` is implemented as a `LOAD_STATE` to the semaphore token register.

## Dependencies
The header depends on local Etnaviv command-buffer, GPU, GEM, and MMU headers plus generated register/command macros. It includes Linux printk indirectly but does not provide logging itself.

## Integration Points
`etnaviv_buffer.c` and `etnaviv_flop_reset.c` use these helpers to construct ring and shader setup command streams. Any new Etnaviv command emission path should use these helpers to stay aligned with existing packet formatting.

## Risks
The helpers trust the caller to reserve enough space and pass valid register addresses and field values. `BUG_ON` in `OUT` turns overflow into a fatal kernel bug. Alignment and packet length mistakes propagate directly to GPU command streams.

## Test/Build Signals
Build signals include command macro resolution and inlining into command emitters. Runtime signals include correct `user_size` accounting, no `BUG_ON` from buffer overflow, and valid command streams observed in debug ring dumps.
