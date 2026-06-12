# Research: sources/linux/sound/soc/soc-devres.c

## Purpose

`soc-devres.c` provides resource-managed wrappers for common ASoC registration operations. It lets drivers register components, cards, deferrable cards, and generic DMAEngine PCM devices with cleanup tied to the lifetime of a `struct device`, reducing manual unregister paths in probe/remove code.

## Important APIs and Data Structures

- `devm_snd_soc_register_component()` registers a component with `snd_soc_register_component()` and stores the component driver pointer in a devres allocation.
- `devm_snd_soc_register_card()` registers a sound card with `snd_soc_register_card()` and stores the card pointer in devres.
- `devm_snd_soc_register_deferrable_card()` marks `card->devres_dev` and delegates to `snd_soc_register_card()` so the core bind path can keep devres ownership even when binding defers.
- `devm_snd_dmaengine_pcm_register()` is compiled under `CONFIG_SND_SOC_GENERIC_DMAENGINE_PCM` and wraps `snd_dmaengine_pcm_register()`.
- Release callbacks are `devm_component_release()`, `devm_card_release()`, and `devm_dmaengine_pcm_release()`.

## Control Flow

Each managed registration wrapper except the deferrable-card helper follows the same pattern. It allocates a small devres object with the matching release callback, calls the normal non-managed registration function, stores the pointer needed for unregister if registration succeeds, and adds the devres object to the device. If registration fails, it frees the devres object and returns the registration error.

For components, the release callback calls `snd_soc_unregister_component_by_driver(dev, *cmpnt_drv)`, which unregisters components on that device matching the original component driver. For cards, the release callback calls `snd_soc_unregister_card()` on the stored card. For DMAEngine PCM, the release callback calls `snd_dmaengine_pcm_unregister()` on the stored device.

The deferrable-card helper is intentionally different: it sets `card->devres_dev = dev` before `snd_soc_register_card()`. The core registration path checks that field and uses its internal devres bind helper so that cards whose bind returns `-EPROBE_DEFER` can still be cleaned up correctly later.

## Dependencies

This file depends on Linux devres APIs, module headers, `sound/soc.h`, and `sound/dmaengine_pcm.h`. It delegates all real registration and unregistration behavior to `soc-core.c` and the DMAEngine PCM layer. The DMAEngine wrapper is conditional on `CONFIG_SND_SOC_GENERIC_DMAENGINE_PCM`.

## Integration Points

Component and machine drivers use these wrappers in probe functions when they want device-lifetime cleanup instead of explicit remove callbacks. `devm_snd_soc_register_deferrable_card()` integrates specifically with `snd_soc_register_card()` logic in `soc-core.c`, where `card->devres_dev` triggers devres-aware card binding and deferred-card list handling. The component release path integrates with component-driver matching rather than a stored component instance, which matches how `snd_soc_register_component()` allocates the component internally.

## Risks

- The component devres object stores only the component driver pointer, so unregistering by driver may remove multiple matching components on the same device.
- Deferrable cards rely on `soc-core.c` honoring `card->devres_dev`; this wrapper does not allocate its own devres entry directly.
- Drivers must not mix managed and unmanaged unregister paths for the same registration, or double-unregister behavior can result.
- DMAEngine PCM support is absent when `CONFIG_SND_SOC_GENERIC_DMAENGINE_PCM` is disabled, so callers must be built under the same Kconfig assumptions.
- The release callbacks assume the stored card/device/component-driver pointers remain valid until device cleanup.

## Test and Build Signals

Build signals are the exported GPL symbols and the `CONFIG_SND_SOC_GENERIC_DMAENGINE_PCM` conditional section. Runtime validation should cover successful managed component/card/PCM registration, failed registration freeing the devres allocation, device teardown invoking the expected unregister callback, deferrable card registration with `-EPROBE_DEFER`, and avoiding explicit unregister when using the managed wrappers.
