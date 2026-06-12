# Research: sources/linux/sound/soc/qcom/qdsp6/q6apm.h

## Purpose
`q6apm.h` is the public contract for the AudioReach APM graph manager. It exposes graph lifecycle, media format, shared-memory, buffer transfer, module lookup, and readiness APIs used by Q6APM front-end and back-end DAI drivers.

## Important APIs and Data Structures
`struct q6apm` holds device and GPR state, command waits/results, locks, DSP state, topology widget list, and IDRs for graph info, subgraphs, containers, and modules. `struct audioreach_graph_data` tracks buffers, period count, current DSP buffer index, and hardware pointer. `struct audioreach_graph` is the refcounted graph cache. `struct q6apm_graph` is the active client graph with callbacks, GPR port, RX/TX data, command wait, and graph/topology references.

The header defines APM client event IDs, write-token masks, session limits, timestamp and last-buffer flags, and PCM channel constants. It declares graph lifecycle, media format, read/write, memory map/unmap, fragment allocation, module lookup, compressed decoder helpers, and `q6apm_get_hw_pointer()`.

## Control Flow
This header does not run code. Its intended call sequence is: open a graph with a callback and graph ID, map memory, allocate fragments, send media formats, prepare/start the graph, issue reads or writes, then stop/free/unmap/close in reverse order. Compressed playback can additionally set real decoder module IDs, enable modules, and set silence trimming metadata.

## Dependencies
The header includes kernel synchronization/allocation/OF headers, ASoC headers, APR/GPR-related transport headers through `linux/soc/qcom/apr.h`, common LPASS definitions, and `audioreach.h` for module config and topology types.

## Integration Points
`q6apm.c` implements the API. `q6apm-dai.c` uses it for FE PCM/compress streams, and `q6apm-lpass-dais.c` uses it for BE hardware port graphs. Topology parsing code populates the graph/module objects referenced through these structs.

## Risks
The header exposes several internal fields, so callers can theoretically depend on layout details rather than API functions. PCM channel constants duplicate definitions in `q6dsp-common.h`. The include guard closing comment names `__APM_GRAPH_`, which does not match `__Q6APM_H__`; this is cosmetic but can confuse audits.

## Test and Build Signals
Compile-time validation is mostly prototype consistency across APM clients and availability of AudioReach types. Runtime validation comes from graph lifecycle and buffer-transfer tests in the DAI users.
