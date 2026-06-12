# Research: sources/linux/sound/soc/qcom/qdsp6/topology.c

## Purpose

`topology.c` loads Qualcomm AudioReach topology firmware for a Q6APM component and translates ASoC topology widgets, routes, links, and controls into in-memory AudioReach graph, subgraph, container, and module metadata.

## Important APIs/Data Structures

- `struct snd_ar_control` stores virtual mixer/control metadata: graph ID, subgraph ID, connected module instance ID, widget, component, and list node.
- Allocation helpers manage `audioreach_graph_info`, `audioreach_sub_graph`, `audioreach_container`, and `audioreach_module` objects in Q6APM IDRs and lists.
- Token parsers read `snd_soc_tplg_private` vendor arrays for graph, container, module, format, DMA, I2S, DisplayPort, logging, and control metadata.
- `audioreach_tplg_ops` wires ASoC topology callbacks for controls, widgets, links, routes, and unload.
- `audioreach_tplg_init()` requests `qcom/<driver_name>/<card_name>-tplg.bin`.

## Control Flow

Topology load calls widget callbacks as firmware objects are created. Nonvirtual widgets parse subgraph/container/module tokens, allocate graph objects, attach module private data, and store the module in the widget dobj. Mixer widgets allocate `snd_ar_control` objects. Route callbacks connect virtual controls to source/sink module instance IDs. Control callbacks implement graph connect/disconnect toggles and volume storage. Unload removes modules, then prunes empty containers, subgraphs, and graph records.

## Dependencies

The file depends on ASoC topology, DAPM, firmware loading, Q6APM driver data, AudioReach structures and helper calls, and UAPI token definitions from `snd_ar_tokens.h`.

## Integration Points

Q6APM component initialization calls `audioreach_tplg_init()`. The graph metadata produced here is later consumed by AudioReach graph open/prepare/control paths in Q6APM/audioreach code.

## Risks

Vendor token parsing assumes expected arrays exist and are well-formed. DAPM route linking is name-based, so topology widget/control names are ABI-like. IDR/list teardown is hierarchical and must stay balanced to avoid stale graph entries. `audioreach_connect_sub_graphs()` assumes the target graph exists.

## Test/Build Signals

Build requires topology and AudioReach APIs. Runtime signals include successful firmware request, successful `snd_soc_tplg_component_load()`, populated Q6APM IDRs, working topology mixer controls, and no leak or stale-ID warnings during topology unload.
