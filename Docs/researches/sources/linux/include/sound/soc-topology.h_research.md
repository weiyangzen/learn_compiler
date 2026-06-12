# Research: sources/linux/include/sound/soc-topology.h

## Purpose
This header defines the ASoC topology loading interface for firmware-described controls, DAPM graphs, widgets, DAIs, DAI links, PCM capabilities, and vendor data.

## Important APIs and Data Structures
`enum snd_soc_dobj_type` classifies dynamic topology-created objects. `struct snd_soc_dobj` is the common dynamic object with type, index, list membership, unload callback, optional control/widget metadata, and private pointer. `struct snd_soc_tplg_kcontrol_ops`, `snd_soc_tplg_bytes_ext_ops`, and `snd_soc_tplg_widget_events` map firmware IDs to driver callbacks. `struct snd_soc_tplg_ops` contains load/unload hooks for controls, DAPM routes, widgets, DAIs, links, vendor data, complete and manifest callbacks, plus arrays of vendor kcontrol and byte-control handlers. When topology support is enabled, APIs include `snd_soc_tplg_get_data()`, `snd_soc_tplg_component_load()`, `snd_soc_tplg_component_remove()`, and `snd_soc_tplg_widget_bind_event()`.

## Control Flow
A component driver provides topology ops and firmware. The topology loader parses firmware blocks, creates dynamic controls/widgets/routes/DAIs/links, calls driver load hooks for customization, links dynamic objects into the component, then calls completion/manifest hooks. Removal walks dynamic objects and invokes unload callbacks.

## Dependencies
The header depends on ASoC UAPI topology structures, firmware loading, ALSA kcontrols, DAPM widgets/routes/contexts, components, cards, DAI links, DAI drivers, and Linux lists. Public loading APIs are conditional on `CONFIG_SND_SOC_TOPOLOGY`.

## Integration Points
Topology data can replace or supplement machine-driver static definitions, particularly for DSP/SOF-style cards. It integrates dynamic objects with `soc.h`, `soc-dapm.h`, and component `dobj_list` ownership.

## Risks
Firmware topology must match the component driver’s callback IDs and expected vendor data. Dynamic object unload ordering is critical to avoid dangling kcontrols, widgets, or DAI links. Disabled topology builds provide only a remove stub, so callers must avoid load paths when the feature is not configured.

## Test and Build Signals
Build signals include topology-enabled and disabled configurations compiling. Runtime signals include successful firmware load, driver callbacks invoked with expected indices and headers, dynamic controls/widgets/routes visible in ASoC, event binding for dynamic widgets, and complete removal without leaked dynamic objects.
