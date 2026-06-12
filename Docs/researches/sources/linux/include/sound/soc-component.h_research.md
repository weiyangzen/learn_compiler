# Research: sources/linux/include/sound/soc-component.h

## Purpose
This header defines the ASoC component abstraction: codec/platform/auxiliary component drivers, runtime component instances, component-level PCM and compressed-audio callbacks, register I/O helpers, lifecycle sequencing, and component dispatch helpers used by PCM runtimes.

## Important APIs and Data Structures
Probe/remove ordering constants run from `SND_SOC_COMP_ORDER_FIRST` to `SND_SOC_COMP_ORDER_LAST`. `struct snd_compress_ops` defines component compressed-stream callbacks. `struct snd_soc_component_driver` describes controls, DAPM widgets/routes, lifecycle callbacks, reg read/write hooks, PCM/compress operations, clock/PLL/jack operations, DT translation, stream events, trigger order, module-open policy, bias flags, topology behavior, and BE fixup settings. `struct snd_soc_component` is the runtime object with name, device, card, active count, driver, DAI list, regmap, I/O mutex, dynamic object list, DAPM context, debugfs fields, and callback mark fields. APIs cover component init/probe/remove, regmap I/O and cache sync, jack/sysclk/PLL/bias operations, module reference management, control notification, compressed ops, and PCM component dispatch.

## Control Flow
Component drivers register a `snd_soc_component_driver` with optional DAI drivers. During card binding, components are initialized, probed in configured order, have controls and DAPM objects added, and are attached to runtimes. PCM and compressed-stream operations fan out through runtime component lists into component callbacks, with rollback parameters used when unwinding partial startup/hw_params/trigger sequences. Removal and suspend/resume run through matching component helpers.

## Dependencies
The header depends on the ASoC core, regmap, DAPM types, compressed audio types, PCM types, device tree phandle arguments, debugfs, user buffers, memory mapping, and module reference rules. It includes `sound/soc.h`, so it is part of the circular ASoC core interface split.

## Integration Points
Components are the core unit behind codecs, platforms, CPU drivers, and auxiliary devices. The APIs integrate component register access with regmap, component controls with ALSA kcontrols, component DAPM with card routing, and component callbacks with `snd_soc_pcm_runtime`.

## Risks
Callback surfaces are broad and mostly optional, so dispatch code must handle missing operations consistently. Module reference behavior changes when `module_get_upon_open` is set. Rollback paths must not double-close or double-free partially initialized streams. Direct driver use of fields marked temporary can break when the core removes them.

## Test and Build Signals
Build signals include codec/platform component drivers compiling with PCM, compressed audio, regmap, topology, and debugfs configurations. Runtime signals include ordered probe/remove, successful regmap cache sync and I/O, correct component callback fanout for PCM and compress streams, clean rollback on failures, and no module refcount leaks across open/close.
