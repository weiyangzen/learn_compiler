# Research: sources/linux/sound/soc/soc-dapm.c

## Purpose

`soc-dapm.c` implements ALSA SoC Dynamic Audio Power Management. It builds and maintains the card-wide graph of widgets and paths, creates DAPM mixer/mux/pin controls, computes which audio blocks need power based on active streams and connected endpoints, sequences register writes and widget events to avoid pops, manages DAPM bias levels, handles DAI-link/widget integration, and exposes debug/status helpers.

## Important APIs and Data Structures

- Internal context: `struct snd_soc_dapm_context` stores bias level, idle-bias policy, owning card/component, target bias, list membership, widget lookup caches, and debugfs root.
- Graph objects: `struct snd_soc_dapm_widget` and `struct snd_soc_dapm_path` are linked through per-widget directional edge lists and the card `paths`/`widgets` lists. Paths can be static, kcontrol-controlled, supply paths, or callback-gated.
- Power sequencing data: `dapm_up_seq[]` and `dapm_down_seq[]` define widget type order for power-up and power-down. `dapm_power_widgets()` builds ordered up/down lists and runs them with `dapm_seq_run()`.
- Context/bias APIs: `snd_soc_dapm_alloc()`, `snd_soc_dapm_init()`, `snd_soc_dapm_force_bias_level()`, `snd_soc_dapm_init_bias_level()`, `snd_soc_dapm_get_bias_level()`, `snd_soc_dapm_get_idle_bias()`, `snd_soc_dapm_set_idle_bias()`.
- Widget/route APIs: `snd_soc_dapm_new_control()`, `snd_soc_dapm_new_control_unlocked()`, `snd_soc_dapm_new_controls()`, `snd_soc_dapm_new_widgets()`, `snd_soc_dapm_free_widget()`, `snd_soc_dapm_free()`, `snd_soc_dapm_add_routes()`, `snd_soc_dapm_del_routes()`.
- Control callbacks: volume and enum get/put helpers, mux/mixer update helpers, and pin switch get/put/info helpers.
- Pin APIs: enable, disable, force-enable, status, and ignore-suspend helpers, with locked and unlocked variants.
- DAI/DAPM APIs: `snd_soc_dapm_new_dai_widgets()`, `snd_soc_dapm_link_dai_widgets()`, `snd_soc_dapm_connect_dai_link_widgets()`, `snd_soc_dapm_stream_event()`, `snd_soc_dapm_stream_stop()`, `snd_soc_dapm_update_dai()`, `snd_soc_dapm_dai_get_connected_widgets()`.
- Supply event helpers: regulator, pinctrl, and clock DAPM event handlers.

## Control Flow

Widget creation starts with `snd_soc_dapm_new_control_unlocked()`. It copies a widget template, applies the component name prefix, requests backing resources for regulator/pinctrl/clock supply widgets, assigns endpoint/supply flags and a `power_check` callback based on widget type, initializes directional edge lists and endpoint caches, adds the widget to the card list, and marks it connected by default.

Routes are added through `snd_soc_dapm_add_routes()`, which resolves source and sink widgets with prefix handling and a short lookup cache. `dapm_add_path()` validates unsupported combinations, allocates a path, initializes static or kcontrol-controlled connection state, adds the path to the card and widget edge lists, updates endpoint flags for dynamic endpoint types, marks adjacent widgets dirty, and invalidates cached endpoint counts when needed.

`snd_soc_dapm_new_widgets()` finalizes newly added widgets after the ALSA card exists. It allocates kcontrol arrays, creates or shares kcontrols for mixers/muxes/PGAs/DAI-link widgets, reads initial register power state, marks widgets dirty, adds debugfs entries, then calls `dapm_power_widgets()`.

The core power computation is `dapm_power_widgets()`. It initializes each DAPM context target bias to standby or off depending on idle-bias policy, resets per-run widget state, walks the dirty list, computes each dirty widget's new power via `dapm_widget_power_check()`, and marks peers dirty when a power change can affect them. It then derives target bias levels from powered widgets, aligns idle-bias contexts to the card-wide maximum, runs pre-sequence bias changes, issues WILL events, powers down widgets first, applies any pending kcontrol register update, powers up widgets, runs post-sequence bias changes, notifies components of stream events, and waits for pop timing if configured.

Endpoint reachability is cached in `widget->endpoints[]`. Path and pin changes invalidate the affected direction recursively. The generic widget power check requires both a connected input endpoint and output endpoint. Supply widgets instead check whether any sink they supply is powered. Always-on style widgets use their connected flag.

Stream events enter through `snd_soc_dapm_stream_event()` or delayed `snd_soc_dapm_stream_stop()`. Each DAI widget is marked dirty, active endpoint flags are toggled on start/stop, endpoint caches are invalidated, and `dapm_power_widgets()` recomputes the graph. Playback stop may be delayed using runtime `pmdown_time` to avoid pop noise between quick reopens.

Codec-to-codec DAI links use synthetic DAPM DAI-link widgets. Their events call DAI startup, hw_params, route-channel updates, prepare, mute/unmute, hw_free, deactivate, shutdown, and runtime allocation/free around power transitions.

## Dependencies

The file depends on Linux async execution, PM runtime, regulator, pinctrl, clock, debugfs, delays, and ALSA PCM/control types. It uses ASoC component/card/DAI helpers, `snd_soc_cnew()` from `soc-core.c`, DAI lifecycle wrappers from `soc-dai.c`, runtime/card iteration macros, DPCM runtime update, and ASoC tracepoints. Register access is abstracted through `snd_soc_component_read()`, `snd_soc_component_update_bits()`, and `snd_soc_component_test_bits()`.

## Integration Points

`soc-core.c` allocates and initializes card/component DAPM contexts, registers component/card widgets and routes, links DAI widgets, connects DAI-link widgets, and calls DAPM sync during card bind, suspend/resume, shutdown, and cleanup. Component drivers supply DAPM widget templates, route tables, controls, event callbacks, and idle/suspend bias policy through their component driver. Machine drivers supply card-level widgets/routes and pin-switch controls, often parsed from device tree by `soc-core.c`.

DAI drivers integrate through stream-name widgets and DAI lifecycle callbacks. Control integration uses normal ALSA kcontrols whose private data is extended with `struct dapm_kcontrol_data`; mixer and mux put callbacks update both register values and graph path connection state. Power-resource widgets integrate with regulator, pinctrl, and clock frameworks through exported event callbacks.

## Risks

- Graph correctness depends on exact widget names, stream names, prefixes, and route control names; mismatches fail route creation or leave paths disconnected.
- Endpoint cache invalidation is subtle. Any new path, pin, or kcontrol state change must invalidate the right direction or stale reachability can produce wrong power decisions.
- Several path combinations are intentionally unsupported, including direct demux-to-mux/mixer dynamic paths, conditional supply paths, and controlled-route deletion.
- DAPM lock discipline is strict; many helpers assert or assume card/DAPM mutex ownership.
- Power sequencing coalesces register writes by sort group, register, subsequence, and context; widget definitions with overlapping masks or incorrect sequence metadata can cause bad writes or ordering.
- Codec-to-codec DAI-link events allocate temporary runtime/params objects and run many DAI callbacks inside DAPM power events, so partial failures must be considered carefully.
- Autodisable kcontrol support creates hidden supply-like widgets and extra paths; stereo autodisable is explicitly warned as unsupported.
- Suspend handling depends on ALSA power state and `ignore_suspend` endpoint flags, so testing only normal runtime paths may miss suspend-only behavior.

## Test and Build Signals

Build-time signals include exported GPL symbols, module metadata, `BUILD_BUG_ON` checks that sequence arrays cover `SND_SOC_DAPM_TYPE_COUNT`, and optional `CONFIG_DEBUG_FS`/PM/runtime-framework branches. Runtime signals include ASoC tracepoints for DAPM walks, paths, widget power, and widget events; debugfs per-widget state and bias level; sysfs DAPM widget state on runtime devices; `dev_err()` route/control failures; and pop-time debug output. Useful validation covers widget/route creation, mux/mixer control changes, pin enable/disable/force paths, endpoint cache invalidation, stream start/stop including delayed playback stop, suspend/resume with ignored pins, regulator/pinctrl/clock supply events, codec-to-codec DAI links, and partial probe/control failures.
