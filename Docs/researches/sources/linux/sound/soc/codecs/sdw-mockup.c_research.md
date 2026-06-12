# Research: sources/linux/sound/soc/codecs/sdw-mockup.c

## Purpose
`sdw-mockup.c` implements a mock SoundWire codec for tests where the host drives the bus and no real codec behavior is needed. It registers a minimal ASoC component and a full-duplex SoundWire DAI with arbitrary sink/source ports.

## Important APIs/Data Structures
`struct sdw_mockup_priv` stores the `sdw_slave`. `snd_soc_sdw_mockup_component` is a trivial component driver. `sdw_mockup_dai` exposes DAI `sdw-mockup-aif1` with DP1 playback and DP8 capture. `sdw_mockup_ops` implements `set_stream`, `shutdown`, `hw_params`, and `hw_free`. `sdw_mockup_slave_ops` provides SoundWire property, status, bus config, and interrupt callbacks.

## Control Flow
SoundWire probe allocates private state, marks `slave->is_mockup_device`, stores the slave pointer, and registers the ASoC component/DAI. `set_stream` stores the SoundWire stream runtime in DAI DMA data. `hw_params` converts PCM parameters to SoundWire stream/port configuration, chooses port 1 for playback or port 8 for capture, and adds the slave to the stream. `hw_free` removes the slave from the stream, while shutdown clears DMA data. `read_prop` declares no DP0, source port 8, sink port 1, full DPN properties, simple channel prepare state machines, and clock-stop capability.

## Dependencies
The file depends on SoundWire core types and registration macros, ASoC DAI/component APIs, SoundWire PCM parameter conversion helpers, and managed allocation. It matches several Intel reserved SoundWire part IDs used for generic, headset, amplifier, and mic mockups.

## Integration Points
This driver integrates with SoundWire bus enumeration through `module_sdw_driver()`. Test machine drivers can attach to `sdw-mockup-aif1`, using playback stream `DP1 Playback` and capture stream `DP8 Capture`. The host-side SoundWire stream lifecycle is exercised through `sdw_stream_add_slave()` and `sdw_stream_remove_slave()`.

## Risks
The implementation intentionally reports static, arbitrary port topology, so it should not be treated as hardware behavior. It returns success for bus config, interrupts, and status updates without side effects. `hw_params` fails if `set_stream` was not called first or if private slave state is absent, making call-order testing important.

## Test/Build Signals
Build coverage requires SoundWire and ASoC support. Runtime signals include successful SoundWire ID match, ASoC component registration, stream setup with DP1/DP8 ports, removal on `hw_free`, and correct behavior when no stream runtime is present.

