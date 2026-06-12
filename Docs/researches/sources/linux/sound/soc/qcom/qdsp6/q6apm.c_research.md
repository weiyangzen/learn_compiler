# Research: sources/linux/sound/soc/qcom/qdsp6/q6apm.c

## Purpose
`q6apm.c` implements the Qualcomm AudioReach Audio Process Manager service over GPR. It loads and manages AudioReach graphs, maps shared memory, sends media/configuration commands to graph modules, transfers shared-memory buffers, exposes graph lifecycle APIs to ASoC DAIs, and registers the topology-capable APM audio component.

## Important APIs and Data Structures
Important exported APIs include `q6apm_graph_open()`, `q6apm_graph_close()`, `q6apm_graph_prepare()`, `q6apm_graph_start()`, `q6apm_graph_stop()`, `q6apm_graph_flush()`, `q6apm_map_memory_fixed_region()`, `q6apm_unmap_memory_fixed_region()`, `q6apm_alloc_fragments()`, `q6apm_free_fragments()`, `q6apm_write_async()`, `q6apm_read()`, `q6apm_graph_media_format_pcm()`, `q6apm_graph_media_format_shmem()`, compressed-module helpers, and `q6apm_is_adsp_ready()`.

The public structs are declared in `q6apm.h`. Internally, `struct audioreach_graph` represents a cached firmware graph packet and refcounted graph instance, while `struct q6apm_graph` is the client-facing graph port with callbacks, RX/TX buffers, wait queue, and selected shared-memory module instance ID. `struct apm_graph_mgmt_cmd` packages subgraph lists for prepare/start/stop/flush/close.

## Control Flow
Probe initializes APM state, IDRs for topology objects, the global `g_apm`, queries DSP state, registers the ASoC topology component, and populates child nodes.

`q6apm_graph_open()` fetches or creates a cached `audioreach_graph` from topology info, sends the graph-open packet, allocates a client graph, chooses RX or TX shared-memory module instance ID, initializes synchronization, and allocates a GPR port with `graph_callback()`. Lifecycle calls send graph-management commands listing all subgraphs. Graph start uses `start_count` so multiple users can share a graph and only the first start or last stop hits the DSP.

Shared memory is mapped once per graph info using `APM_CMD_SHARED_MEM_MAP_REGIONS`, with the callback storing `mem_map_handle`; unmap clears it. Buffer fragments are represented as contiguous physical periods in `rx_data` or `tx_data`. Write/read commands select the current DSP buffer index, fill physical address and mem-map handle, advance the ring index, and send async GPR packets. `graph_callback()` validates completion addresses, updates atomic hardware pointers, and forwards client events.

## Dependencies
The file depends on GPR/APR infrastructure, ASoC topology APIs, `audioreach.h` helpers and topology data structures, kernel IDR/list/kref/wait/mutex primitives, and sound codec constants. It is the GPR counterpart to the older APR ASM/AFE path.

## Integration Points
The GPR driver matches `qcom,q6apm`. `q6apm-dai.c` and `q6apm-lpass-dais.c` consume the exported graph APIs. Topology loading through `audioreach_tplg_init()` fills graph info/module/container/subgraph IDRs that `q6apm_get_audioreach_graph()` and module lookups require. ALSA callbacks receive APM client events from `graph_callback()`.

## Risks
Graph sharing depends on correct `start_count` balance; extra stops can underflow into unwanted stop commands. `q6apm_get_audioreach_graph()` sends graph open but does not visibly check its return before returning the graph. Buffer completion paths assume tokens are valid indices into allocated buffers. Global `g_apm` is a singleton readiness hook and is not cleared in `apm_remove()` in the visible code. There are duplicated lines in callback code, suggesting source hygiene issues that build tooling may catch.

## Test and Build Signals
Build signals include GPR driver registration, topology component registration, and exported symbol resolution for APM DAI users. Runtime signals include successful topology load, graph open/prepare/start/stop responses, memory map/unmap response handles, period callbacks from read/write completions, and `q6apm_is_adsp_ready()` returning a nonzero DSP state after probe.
