# Research: sources/linux/sound/soc/intel/catpt/pcm.c

## Purpose
`pcm.c` implements the CATPT ASoC platform component, frontend/backend DAI definitions, PCM stream lifecycle, DSP stream allocation, page-table construction, period notification handling, SSP backend format programming, mixer controls, DAPM widgets/routes, and stream-template arming from loaded firmware modules.

## Important APIs/Data Structures
Important types are `struct catpt_stream_template`, `struct catpt_stream_runtime`, and `struct catpt_control_data`. Public functions are `catpt_stream_find()`, `catpt_stream_update_position()`, `catpt_arm_stream_templates()`, and `catpt_register_plat_component()`. Static tables define stream templates for system, capture, offload, loopback, and Bluetooth paths; `dai_drivers[]` defines FE pins and BE SSP ports; `component_kcontrols[]`, widgets, and routes expose ALSA controls and DAPM graph.

## Control Flow
DAI startup allocates runtime state, a DMA page table, and persistent SRAM. `hw_params` maps ALSA params into `catpt_audio_format`, arranges the scatter-gather page table, builds `catpt_ring_info`, sends `ALLOCATE_STREAM`, applies saved controls, and links the stream into `cdev->stream_list`. `prepare` resets and pauses the DSP stream. `trigger` resumes/pauses and updates low-power clock; offload streams also push write positions in buffer halves. IRQ notifications call `catpt_stream_update_position()`, which advances offload write position and reports `snd_pcm_period_elapsed()`. `hw_free` removes the stream and sends reset/free.

## Dependencies
It depends on ALSA SoC, PCM params, TLV controls, runtime PM, `linux/cleanup.h`, and local `core.h`/`messages.h`. It relies on firmware module metadata produced by `loader.c` and IPC message wrappers from `messages.c`.

## Integration Points
`device.c` registers this component as `"catpt-platform"` and board machines bind to it. `ipc.c` calls `catpt_stream_update_position()` for firmware position notifications. `loader.c` calls `catpt_arm_stream_templates()` after first boot. Runtime PM is used when backend SSP formats are programmed from `catpt_dai_pcm_new()`.

## Risks
Stream list locking must protect control application, lookup, and notification state. Page-table packing writes two PFNs across 32-bit slots with odd/even offsets; layout errors break DMA. The offload write-position algorithm assumes firmware consumes buffer halves. Control private data uses compound literals stored in static control definitions, so lifetime depends on static storage of the initializer object. WAVES controls are stubs returning success without behavior.

## Test/Build Signals
Build signals include successful ASoC component/DAI registration and control macro compilation. Runtime signals include successful stream allocate/free IPC, stable PCM pointer reads, period wakeups from notifications, correct SSP format IPC on backend creation, and ALSA mixer controls preserving values across stream creation.
