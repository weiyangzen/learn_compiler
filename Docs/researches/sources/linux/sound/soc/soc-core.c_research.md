# Research: sources/linux/sound/soc/soc-core.c

## Purpose

`soc-core.c` is the central ALSA SoC card/component/runtime coordinator. It owns the global registered-component list, sound-card registration and teardown, DAI-link to runtime binding, component and DAI registration, card power-management entry points, debugfs/sysfs setup, and a set of device-tree helper APIs used by machine drivers. It is the file that turns machine-driver descriptions (`struct snd_soc_card`, `struct snd_soc_dai_link`) plus registered component drivers into an instantiated ALSA sound card.

## Important APIs and Data Structures

- Global state: `client_mutex`, `component_list`, and `unbind_card_list` serialize component/card matching and deferred card rebinding.
- Public card APIs: `snd_soc_register_card()`, `snd_soc_unregister_card()`, `snd_soc_poweroff()`, and exported `snd_soc_pm_ops`.
- Runtime APIs: `snd_soc_get_pcm_runtime()`, `snd_soc_add_pcm_runtimes()`, `snd_soc_remove_pcm_runtime()`, `snd_soc_runtime_set_dai_fmt()`.
- Component/DAI APIs: `snd_soc_component_initialize()`, `snd_soc_add_component()`, `snd_soc_register_component()`, `snd_soc_unregister_component_by_driver()`, `snd_soc_register_dai()`, `snd_soc_unregister_dai()`, `snd_soc_find_dai()`, `snd_soc_find_dai_with_mutex()`, `snd_soc_lookup_component*()`.
- Control helpers: `snd_soc_cnew()`, `snd_soc_add_component_controls()`, `snd_soc_add_card_controls()`, `snd_soc_add_dai_controls()`.
- Device-tree helpers: parsers for card names, simple DAPM widgets, pin switches, audio routing, auxiliary devices, TDM slots, DAI formats, clock provider roles, and DAI-link CPU/codec component arrays.
- Core structures handled here include `struct snd_soc_card`, `struct snd_soc_pcm_runtime`, `struct snd_soc_component`, `struct snd_soc_dai`, `struct snd_soc_dai_link`, and `struct snd_soc_dai_link_component`.

## Control Flow

Card registration starts in `snd_soc_register_card()`. It validates `card->name` and `card->dev`, allocates the card DAPM context, initializes card lists and mutexes, stores the card in device driver data, then calls `snd_soc_bind_card()` under `client_mutex`. For devres-deferrable cards, a bind that returns `-EPROBE_DEFER` places the card on `unbind_card_list` so later component registration can retry it.

`snd_soc_bind_card()` is the main instantiate path. It locks the card root mutex, fills dummy CPU/codec DAIs for zero-length link arrays, initializes the card-level DAPM context, applies topology FE/BE overrides, binds auxiliary devices, creates `snd_soc_pcm_runtime` objects for every DAI link, allocates an ALSA `snd_card`, initializes debugfs and resume work, registers card DAPM widgets, probes the card, probes link components, probes auxiliary components, probes DAIs, initializes each runtime, links DAI widgets in DAPM, adds card controls and routes, sets card names, runs late probe, creates new DAPM widgets, registers the ALSA card, marks endpoints dirty, and runs a DAPM sync. Any failure jumps to cleanup.

Runtime creation is handled by `snd_soc_add_pcm_runtime()` and `soc_new_pcm_runtime()`. The sanity checker validates CPU, codec, and platform component declarations; components are found by name, device node, or DAI arguments. The runtime stores ordered CPU and codec DAI pointers plus a deduplicated component list. Channel maps are filled by `snd_soc_compensate_channel_connection_map()` for common 1:1, 1:N, and N:1 cases, while N:M with mismatched counts requires an explicit map.

Component registration flows through `snd_soc_register_component()` into `snd_soc_component_initialize()` and `snd_soc_add_component()`. DAIs are registered and named, optional endianness format expansion is applied, a regmap is discovered if the driver has no direct read/write callbacks, the component enters `component_list`, and any deferred cards are rebound. Component removal unregisters DAIs, unbinds any instantiated card using the component, and places the card back on `unbind_card_list` if it had been instantiated.

Suspend/resume is split. `snd_soc_suspend()` mutes active playback DAIs, suspends PCMs, flushes delayed power-down work, sends DAPM suspend events, syncs DAPM endpoints, and suspends components that are already at off/standby bias. `snd_soc_resume()` selects default pinctrl state for active components and schedules `soc_resume_deferred()`, which resumes components, sends DAPM resume events, unmutes playback, syncs endpoints, and restores ALSA power state to D0.

## Dependencies

The file depends on Linux driver core, platform devices, PM, DMI, ACPI, OF graph/phandle parsing, debugfs, pinctrl, regmap discovery through component helpers, and ALSA core/PCM/control APIs. It includes ASoC headers for DPCM, topology, links, DAPM, components, cards, and tracepoints. It calls into helpers implemented outside this file, including `soc_new_pcm()`, `snd_soc_pcm_component_free()`, `snd_soc_component_*()`, `snd_soc_card_*()`, `snd_soc_link_*()`, DPCM update/debugfs helpers, and DAPM APIs from `soc-dapm.c`.

## Integration Points

Machine drivers integrate by filling `struct snd_soc_card`, `struct snd_soc_dai_link`, controls, routes, widgets, aux devices, optional DMI/name fields, and card callbacks. Component drivers integrate by registering a `struct snd_soc_component_driver` plus DAI driver array. DAI callbacks are later invoked through `soc-dai.c` wrappers during PCM setup and trigger paths. DAPM integration is pervasive: card/component DAPM contexts are initialized here, widgets/routes are registered here, and DAI widgets are linked through `snd_soc_dapm_link_dai_widgets()` and `snd_soc_dapm_connect_dai_link_widgets()`.

Device tree integration is provided by exported helpers that parse `sound-dai`, route strings, simple widgets, TDM slot masks, aux-device phandles, `dai-format`, clock inversion, and clock-provider properties. The legacy `soc-audio` platform driver remains as a compatibility shim that warns machine drivers to use `snd_soc_register_card()`.

## Risks

- Card/component matching is intentionally first-match in several places, so duplicate component names, duplicate OF nodes, or multiple components on one device can bind unexpectedly.
- The global `client_mutex` and card/DAPM mutexes have strict lock-order assumptions; violating them risks deadlocks or lockdep failures.
- Error handling in `snd_soc_bind_card()` depends on complete cleanup from partially initialized phases. New phases must be matched by cleanup in `soc_cleanup_card_resources()`.
- DAI-link declarations can fail late with `-EPROBE_DEFER` if components or DAIs are not yet registered.
- Auto-selected DAI formats only work when every DAI publishes `.auto_selectable_formats`; otherwise the machine-specified format remains authoritative.
- Component unregister can unbind an active card and put it onto the deferred list, so users of component lifetimes must tolerate full card teardown/rebind.
- Device-tree parsers allocate card-owned arrays and hold phandle references; callers must use the matching put helpers for CPU/codec DAI-link component arrays.

## Test and Build Signals

Build-time signals include exported symbols, module metadata, `module_init(snd_soc_init)`, `module_exit(snd_soc_exit)`, and `BUILD_BUG_ON` coverage indirectly through DAPM sequence users. Runtime diagnostics are mostly `dev_err()`, `dev_warn()`, `dev_dbg()`, tracepoints from ASoC, sysfs `pmdown_time`, sysfs DAPM widget state via runtime devices, and debugfs files under `asoc/` for registered DAIs, components, card DAPM roots, and pop timing. Functional validation should exercise card probe/unprobe, component registration order with probe deferral, suspend/resume, DAI-link format negotiation, DAI-link channel maps, DT parsing helpers, and cleanup after partial bind failures.
