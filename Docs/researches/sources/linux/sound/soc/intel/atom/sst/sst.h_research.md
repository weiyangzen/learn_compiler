# Research: sources/linux/sound/soc/intel/atom/sst/sst.h

## Purpose
This private header defines the SST core driver context, firmware image format, register offsets, stream state, IPC wait blocks, memory-copy bookkeeping, PM save buffers, operation table, and internal function prototypes.

## Important APIs/Data Structures
- Constants define driver name, suspend delay, firmware signatures, register offsets, firmware virtual base, and block timeout.
- `enum sst_states`, `enum sst_stream_states`, and `enum sst_ram_type` describe firmware, stream, and firmware block states.
- Register unions model shim interrupt/status registers and MRFLD config/status bits.
- `struct sst_block` tracks synchronous IPC waits.
- `struct stream_info` stores firmware stream status, callbacks, allocation params, channel count, pipe ID, and task ID.
- Firmware structures include `sst_fw_header`, `fw_module_header`, and `fw_block_info`.
- `struct intel_sst_drv` is the central per-device state object.
- `struct intel_sst_ops` abstracts platform-specific DSP operations.

## Control Flow
This header has no executable flow, but the declared state machines drive the implementation: bus drivers fill `intel_sst_drv`, core init populates ops/lists/streams, stream helpers mutate `stream_info`, and IPC helpers allocate `sst_block` entries to wait for firmware responses.

## Dependencies
It includes Linux firmware definitions and assumes many included C files provide ASoC, PCI, PM, and IPC message types. It depends on `sst-mfld-dsp.h` indirectly through consumers for IPC structs and stream params.

## Integration Points
All files in `sources/linux/sound/soc/intel/atom/sst/` include this header. Platform-level files reach the core through prototypes exported here via `sst_register()`, `sst_unregister()`, and callback operations exposed in `sst-mfld-platform.h`.

## Risks
`intel_sst_drv` is broad shared mutable state protected by several different locks, so lock ordering and field ownership are subtle. Several register unions use bitfields over fixed-width words, which is ABI-sensitive. The `streams[MAX_NUM_STREAMS+1]` array depends on `max_streams` never exceeding its compile-time bound. Timeout handling changes firmware state directly.

## Test/Build Signals
Compilation of every SST core object validates prototype and struct consistency. Runtime signals include stable stream state transitions, correct IPC wait completion, firmware parsing, and PM context save/restore using the fields defined here.
