# Research: sources/linux/drivers/soundwire/cadence_master.h

## Purpose
This header defines the shared Cadence SoundWire Master context, PDI/stream data structures, and exported helper APIs used by platform-specific Cadence-based SoundWire drivers.

## Important APIs and Data Structures
- `struct sdw_cdns_pdi` describes a physical data interface, channel range, direction, and stream type.
- `struct sdw_cdns_streams` groups bidirectional, input, and output PDI pools and counts.
- `struct sdw_cdns_stream_config` supplies PDI counts during initialization.
- `struct sdw_cdns_dai_runtime` stores DAI-to-stream runtime state.
- `struct sdw_cdns` contains device, bus, register base, response buffer, completion, PDI pools, work items, DAI runtimes, loopback state, and status-update lock.
- Exported declarations cover probe, IRQ handling, init/reset, PDI allocation, stream config, transfers, ping status, bus config, debugfs, clock stop/restart, and BPT/BRA helpers.

## Control Flow
This header establishes call contracts. Platform drivers initialize a `struct sdw_cdns`, call probe/init/reset functions, wire IRQ handlers, allocate PDIs, configure streams, and expose SoundWire master ops that point to the transfer and ping helpers.

## Dependencies
The header includes ASoC definitions and the private SoundWire `bus.h`. It depends on public SoundWire stream, bus, and BPT message types.

## Integration Points
- Intel and other Cadence-based platform drivers use this header to share the common IP implementation.
- SoundWire core integration is through `struct sdw_bus` embedded in `struct sdw_cdns`.
- ASoC integration is through DAI runtime and `cdns_set_sdw_stream()`.
- BPT/BRA helper declarations support higher-level bulk transfer implementations outside this file.

## Risks
- The context exposes many fields directly, so platform drivers can couple tightly to helper internals.
- `response_buf` sizing relies on the documented FIFO behavior and must remain consistent with command length constants.
- PDI loopback fields are debugfs-controlled and can redirect port programming in the implementation.
- BPT helper prototypes use raw buffers and sizes; callers must enforce alignment and bounds.

## Test and Build Signals
- Header compile coverage comes from `cadence_master.c` and platform drivers that include it.
- ABI-like source compatibility should be checked when adding fields or changing helper signatures.
- Integration tests should verify platform drivers initialize mandatory fields before calling shared helpers.
