# Research: sources/linux/sound/soc/qcom/qdsp6/q6apm-dai.c

## Purpose
`q6apm-dai.c` implements the AudioReach/Q6APM front-end ASoC component for PCM and compressed playback. It connects ALSA FE PCM/compress operations to `q6apm_graph` shared-memory endpoints, manages DMA buffers and period accounting, and translates ALSA codec/format parameters into AudioReach module configuration.

## Important APIs and Data Structures
The component driver `q6apm_fe_dai_component` provides `.open`, `.close`, `.prepare`, `.hw_params`, `.pointer`, `.trigger`, `.ack`, `.pcm_new`, `.pcm_free`, and compress ops.

`struct q6apm_dai_rtd` is the per-stream runtime state: ALSA substream or compress stream, codec params, DMA buffer, physical address with optional SID bits, PCM size/count/periods, counters for bytes sent/received/copied, queue pointer, stream state, graph pointer, and drain/gapless flags. `struct q6apm_dai_data` stores the optional IOMMU SID parsed from DT.

The file uses `q6apm_graph_open()`, `q6apm_graph_media_format_shmem()`, `q6apm_graph_media_format_pcm()`, `q6apm_alloc_fragments()`, `q6apm_map_memory_fixed_region()`, `q6apm_write_async()`, `q6apm_read()`, and graph lifecycle helpers from `q6apm.c`.

## Control Flow
For PCM, `.open` allocates runtime state, opens an AudioReach graph for the CPU DAI ID, applies hardware constraints, and records the physical DMA address. `.pcm_new` allocates a fixed DMA buffer and maps it to the DSP for each existing substream. `.hw_params` records buffer size, periods, and sample width. `.prepare` sets shared-memory and processing media formats, allocates graph fragments, prepares and starts the graph, and for capture prequeues all period reads. Playback `.ack` compares ALSA application pointer with `queue_ptr` and queues new write buffers. Callback `event_handler()` advances ALSA periods and requeues capture reads.

For compressed playback, `.open` allocates a private coherent DMA buffer, opens the graph, and enables the placeholder decoder module. `.set_params` selects the real decoder module, sends media formats, maps fragments, prepares and starts the graph. `.copy` copies user bytes into the ring buffer and kicks the DSP if no data is in flight. `event_handler_compr()` handles write completions, updates copied bytes, queues more fragments, and sends EOS for drain handling.

## Dependencies
The file depends on ALSA PCM and compress APIs, DMA mapping, ASoC component registration, DT IOMMU parsing, and `q6apm.h`. It also uses AudioReach helper APIs from `audioreach.h` such as default channel mapping, compressed parameter sends, and EOS sends.

## Integration Points
It registers as a platform driver for compatible `qcom,q6apm-dais`. CPU DAI IDs select AudioReach graph IDs. The APM service component and topology loader provide graph descriptions, while machine drivers connect these FE DAIs to BE DAIs. ALSA userspace interacts through PCM and compress device nodes.

## Risks
Stream state and byte counters are split between callbacks, ALSA ops, and spinlocked sections; races can affect underrun/drain behavior. PCM `.close` stops and frees only when state is nonzero, so partially prepared failures must leave state consistent. Compressed `.open` returns directly on DMA allocation failure without closing the already opened graph in the visible code. The source also contains duplicated `return ret;` and duplicated `prtd->graph = NULL;` lines, which are harmless semantically but indicate patch-history artifacts.

## Test and Build Signals
Build should validate component/compress ops signatures and `q6apm_*` exported symbol use. Runtime signals include successful PCM open/prepare/start, period interrupts via `snd_pcm_period_elapsed()`, correct capture requeueing, compress drain notifications, no DSP memory-map failures, and stable pointer reporting from `q6apm_get_hw_pointer()`.
