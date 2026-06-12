# Research: sources/linux/sound/soc/qcom/qdsp6/audioreach.h

## Purpose

This header defines the AudioReach/APM protocol surface used by Qualcomm QDSP6 ASoC drivers. It contains module ids, APM command ids, parameter ids, packed command payload structures, graph topology data structures, module configuration structures, and exported helper prototypes implemented by `audioreach.c`.

## Important APIs/data structures

- `MODULE_ID_*` constants identify AudioReach modules such as shared memory endpoints, gain, PCM conversion/encode/decode, I2S, codec DMA, DisplayPort sink, MFC, SAL, gapless, speaker protection, and compressed decoders.
- `APM_CMD_*`, `DATA_CMD_*`, and response ids define graph lifecycle, config, shared-memory map/unmap, media format, buffer, and EOS commands.
- Packed protocol structures model APM headers, module parameter data, graph subgraph/container/module/connection configs, shared-memory payloads, PCM/compressed media formats, hardware endpoint configs, codec DMA configs, clocks, power modes, volume, and speaker protection params.
- `struct audioreach_graph_info`, `struct audioreach_sub_graph`, `struct audioreach_container`, and `struct audioreach_module` describe an in-kernel topology graph built from DAPM/topology data.
- `struct audioreach_module_config` carries runtime format and endpoint data from ALSA/Q6APM paths into module-specific setters.
- Exported prototypes include packet allocation, graph packet construction, synchronous command send, media-format programming, gain control, generic u32 params, compressed params, EOS, and graph buffer cleanup.

## Control flow

This file is declarative. The intended flow is: topology code creates graph/subgraph/container/module lists using the structures here; `audioreach.c` allocates GPR/APM packets from these structures; Q6APM sends graph-open, set-config, buffer, and EOS commands using the ids and packed payload formats defined here.

## Dependencies

The header depends on Linux types, Qualcomm APR/GPR definitions through `<linux/soc/qcom/apr.h>`, ALSA topology/user token definitions through `<uapi/sound/snd_ar_tokens.h>`, and ASoC types through `<sound/soc.h>`. It forward-declares `struct q6apm` and `struct q6apm_graph` to avoid pulling in the full APM implementation.

## Integration points

`audioreach.c` consumes nearly every protocol definition in this header. Q6APM, APM DAI, LPASS DAI, topology, and compressed-audio code use the graph and module configuration structures. Device-specific hardware endpoint modules such as I2S, DisplayPort, and codec DMA bridge this protocol to LPASS/QDSP6 port configuration.

## Risks

The packed protocol structures must match DSP firmware ABI exactly; field size, order, alignment, and flexible-array sizing errors can cause hard-to-debug DSP command failures. Some constants are duplicated or similarly named, such as `MODULE_ID_WR_SHARED_MEM_EP`, increasing maintenance risk. Channel limits in helper code may be stricter than the struct definitions. Adding a new AudioReach module requires coordinated updates to ids, payload structs, topology parsing, and `audioreach_set_media_format()`.

## Test/build signals

Build signals include successful compilation of `audioreach.c`, q6apm, topology, and APM DAI users. Runtime signals include successful graph open, set-config, shared-memory buffer exchange, EOS handling, and absence of DSP `error_code`/timeout responses when programming module formats. ABI issues usually appear as `DSP returned error` logs or graph command timeouts.
