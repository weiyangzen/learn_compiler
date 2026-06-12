# Research: sources/linux/kernel/printk/printk_ringbuffer.h

## Purpose

`printk_ringbuffer.h` defines the public and internal-facing data structures, bootstrap macros, state encoding, and reader/writer interfaces for the lockless printk ringbuffer.

## Important APIs and Data Structures

- `struct printk_info` stores per-record metadata: sequence, timestamp, text length, facility, flags, level, caller ID, optional execution context, and device-printk info.
- `struct printk_record` is the caller-facing read/write buffer descriptor.
- `struct prb_desc`, `struct prb_data_ring`, `struct prb_desc_ring`, and `struct printk_ringbuffer` describe the descriptor ring, text data ring, and top-level object.
- `struct prb_reserved_entry` is the writer's opaque reservation/commit handle.
- `enum desc_state` defines descriptor lifecycle states.
- `DEFINE_PRINTKRB()` and `_DEFINE_PRINTKRB()` create statically initialized ringbuffers.
- Reader helpers include `prb_rec_init_rd()`, `prb_for_each_record()`, and `prb_for_each_info()`. Writer helpers include `prb_rec_init_wr()` and reserve/commit declarations.

## Control Flow

The header bootstraps a ringbuffer by placing both head and tail at the final descriptor array slot, initializing that descriptor as reusable and data-less, and preloading sequence values so the first reservation receives sequence zero. Text data logical positions and descriptor IDs are initialized near overflow boundaries to exercise wrap handling early.

Writers initialize a `printk_record` with a requested text size, reserve storage, fill returned buffers, and commit. Readers provide optional metadata/text buffers and call read APIs directly or through iteration macros. On 32-bit builds, helper logic expands lower 32-bit sequence values back to full `u64` values relative to the ringbuffer's first sequence.

## Dependencies

The header depends on Linux atomics, bit definitions, device-printk metadata, types, `TASK_COMM_LEN` when execution-context tracking is enabled, and public printk/RCU-style conventions for lockless data access.

## Integration Points

This is the interface consumed by printk core code and by the KUnit stress test. The static definition macros are used to instantiate ringbuffers without runtime setup, while `prb_init()` supports externally allocated buffers. Console and log readers use the iteration/read APIs to detect gaps and obtain metadata-only reads when text copying is unnecessary.

## Risks

The bootstrap values are subtle: changing initial head/tail IDs or sequence sentinels can break empty-buffer behavior or first-record sequence assignment. The state encoding assumes descriptor IDs fit below the top two state bits. The 32-bit sequence folding deliberately tolerates consoles lagging less than `2^31` records; larger lags lose unambiguous reconstruction.

## Test and Build Signals

Successful builds must satisfy static macro initialization and compile both 32-bit and 64-bit sequence helpers. Runtime signals include sequence zero assigned to the first real record, empty ring reads returning no record, iteration macros skipping overwritten records through `info.seq`, and KUnit coverage of static plus runtime initialization.
