# Research: sources/linux/sound/soc/soc-topology.c

## Purpose
`soc-topology.c` loads binary ASoC topology firmware into dynamic ASoC objects. It parses topology headers in ordered passes, creates controls, DAPM widgets, DAPM routes, FE DAIs, FE DAI links, BE DAI configurations, and physical link configurations, and removes those dynamic objects when loading fails or the component is removed.

## Important APIs/Data Structures
- `struct soc_tplg` is the parse context: firmware, current header/data positions, pass number, component, device, index, and optional component topology ops.
- Pass constants order parsing as manifest, vendor data, controls, widgets, PCM/DAI, graph, BE DAI, and link configuration.
- Standard `io_ops[]` maps topology control IDs to generic ASoC control callbacks from `soc-ops.c` and DAPM control callbacks.
- `snd_soc_tplg_widget_bind_event()` binds topology widget event IDs to driver event handlers.
- `snd_soc_tplg_component_load()` is the exported loader entrypoint.
- `snd_soc_tplg_component_remove()` is the exported dynamic-object cleanup entrypoint.
- Dynamic objects are tracked on `comp->dobj_list` through `struct snd_soc_dobj`.

## Control Flow
The loader validates its component, card, card device, and firmware inputs, initializes a `soc_tplg` context, and calls `soc_tplg_load()`. Header processing loops over every pass from manifest through link configuration. For each pass it restarts at the firmware beginning, validates each header's size, magic, ABI, and payload size, and dispatches only headers belonging to the current pass.

Control loading creates mixer, enum, or bytes controls. It validates names and element sizes, allocates the corresponding ASoC private control structure, copies fields from little-endian topology data, binds get/put/info or TLV handlers from vendor ops first and standard ops second, optionally creates TLV dB-scale data, calls component `control_load`, adds the kcontrol to the card, and records a dynamic object.

DAPM widget loading maps topology widget IDs to kernel widget IDs, creates optional embedded controls, calls component widget hooks, registers the widget with locked or unlocked DAPM APIs depending on card instantiation, then records the widget dynamic object. Graph loading allocates routes, validates and duplicates source/sink/control strings, calls optional route hooks, adds routes to DAPM, and records route objects.

PCM loading creates a DAI driver from stream caps, registers it, then creates a dynamic FE DAI link with dummy codec/platform components and DPCM enabled. Physical DAI loading finds a registered DAI by name and ID and updates stream capabilities and flags. Physical link loading finds an existing card link by ID and optional name/stream-name fragments, applies hardware format and flags, calls component link hooks, and records the backend link for unload callbacks.

Removal walks passes in reverse and deletes dynamic objects by type: controls, routes, widgets, DAI drivers, FE links, and backend-link metadata. On load failure, `snd_soc_tplg_component_load()` invokes the same removal path.

## Dependencies
- Firmware data structures from `<sound/soc-topology.h>` and ALSA topology ABI constants.
- ASoC control, DAPM, component, card, DAI, and DAI-link registration APIs.
- Generic ASoC control callbacks from `soc-ops.c`.
- Optional component-provided `struct snd_soc_tplg_ops`, kcontrol ops, bytes-ext ops, widget events, and unload hooks.

## Integration Points
- Component drivers call `snd_soc_tplg_component_load()` after acquiring firmware and provide optional ops for vendor data and object customization.
- Topology-generated controls become ALSA card controls.
- Topology-generated widgets and routes become DAPM graph nodes and edges.
- Topology-generated FE links feed `soc-pcm.c` DPCM runtime creation, while BE DAI/link configs customize already registered physical DAIs and links.
- `soc-topology-test.c` validates several loader input and cleanup paths.

## Risks
- Binary parsing is size- and offset-sensitive; every object must validate counts, payload sizes, struct sizes, string termination, and ABI versions before dereference.
- Multiple ordered passes mean objects can be out of order in firmware, but cleanup must reverse the resulting dependency graph.
- Handler binding can fail if topology op IDs do not match either vendor or standard operation tables.
- Dynamic objects mix devm allocations, ASoC-owned widgets, ALSA controls, and card runtime objects; ownership differs by object type.
- Backend links are not allocated by topology, so removal only unloads metadata and resets dynamic-object state.
- As present in this source, a few duplicate lines appear in control/link-format branches and should be caught by build or review if they affect compilation.

## Test/Build Signals
- KUnit coverage is provided by `soc-topology-test.c` for NULL inputs, malformed headers, empty manifests, PCM topology, and repeated reloads.
- Build coverage should also include topology controls, widgets, routes, BE DAIs, BE links, vendor ops, bytes-ext TLV controls, and unload hooks.
- Runtime success signals include topology debug logs for each pass, created ALSA controls, DAPM widgets/routes, registered DAIs, added FE runtimes, and clean `snd_soc_tplg_component_remove()` behavior.
