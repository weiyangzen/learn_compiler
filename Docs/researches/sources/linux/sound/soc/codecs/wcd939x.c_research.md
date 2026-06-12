# Research: sources/linux/sound/soc/codecs/wcd939x.c

## Purpose

`wcd939x.c` is the main ASoC platform/component driver for Qualcomm WCD9390/WCD9395 codecs. It coordinates the parent codec device, RX and TX SoundWire child devices, ALSA component registration, DAPM audio routing, SoundWire port selection, micbias handling, MBHC headset detection, Type-C analog audio mux notifications, runtime PM, and codec interrupt wiring.

## Important APIs/Data Structures

- `struct wcd939x_priv` is the central runtime state. It stores TX/RX SoundWire device pointers, regmap, component pointer, MBHC state/configuration, class-H controller, IRQ domain/chip data, jack pointer, micbias reference counts, TX ADC modes, RX headphone mode, reset GPIO, watchdog IRQs, compander flags, and optional Type-C state.
- `wcd_mbhc_fields`, `wcd939x_irqs`, and `wcd939x_regmap_irq_chip` map codec register bits into the shared WCD MBHC and regmap IRQ frameworks.
- `wcd939x_snd_controls`, `wcd9390_snd_controls`, and `wcd9395_snd_controls` expose ALSA controls for SoundWire ports, companders, headphone mode, TX ADC mode, volumes, LDOH, impedance, and detected headphone type.
- `wcd939x_dapm_widgets` and `wcd939x_audio_map` describe AMIC/DMIC ADC capture paths, micbias supplies, SoundWire TX mixers, RX DAC/PGA/headphone/ear paths, and power sequencing callbacks.
- `wcd939x_dais` registers two DAIs: `wcd939x-sdw-rx` for playback and `wcd939x-sdw-tx` for capture, with 8 kHz through 384 kHz integer and fractional rates and 16/24/32-bit formats.
- SoundWire DAI callbacks delegate to helpers declared in `wcd939x.h`: `wcd939x_sdw_hw_params()`, `wcd939x_sdw_free()`, and `wcd939x_sdw_set_sdw_stream()`.

## Control Flow

Probe starts in `wcd939x_probe()`: allocate private state, initialize micbias metadata, parse DT supplies/reset/MBHC data, optionally register Type-C mux/switch hooks, collect RX/TX SoundWire component matches, reset the codec, register as a component master, and enable runtime PM.

Binding continues in `wcd939x_bind()`: optional Type-C orientation switch is acquired, RX/TX SoundWire children are bound and looked up, device links are installed so the TX register-interface slave stays available, the TX SoundWire regmap becomes the codec regmap, nested regmap IRQ support is initialized, micbias voltages are programmed, chip version is logged, and the ASoC component/DAIs are registered.

ASoC component probe (`wcd939x_soc_codec_probe()`) waits for TX SoundWire initialization, initializes the component regmap, resumes runtime PM, reads the variant ID, allocates class-H control, runs `wcd939x_io_init()`, configures interrupts as edge-triggered, requests PDM watchdog IRQs, adds variant-specific controls, and initializes MBHC.

Audio path control is mostly DAPM-driven. RX clock, RDAC, headphone PGA, ear PGA, ADC, DMIC, micbias, and TX SoundWire mixer callbacks program register bits and enforce hardware delays. TX ADC mode controls affect SWR TX clock rate selection through `wcd939x_tx_swr_ctrl()`. SoundWire port controls update `wcd939x_sdw_priv.port_config` channel masks through `wcd939x_connect_port()`.

MBHC flow is callback-based. `wcd939x_mbhc_init()` passes `mbhc_cb` and field mappings to `wcd_mbhc_init()`. The callbacks manage MBHC clocks/bias, micbias requests, button thresholds, moisture detection, headphone pull-down/up, Type-C ground/mic swapping, and impedance measurement. `wcd939x_wcd_mbhc_calc_impedance()` temporarily reprograms MBHC/zdet registers, measures left/right impedance ramps, applies efuse calibration, classifies mono/stereo, then restores saved registers.

Removal unwinds through `wcd939x_soc_codec_remove()`, `wcd939x_unbind()`, and `wcd939x_remove()`, freeing MBHC/class-H state, IRQs, device links, SoundWire child references, component registration, component master registration, and runtime PM state.

## Dependencies

- Linux kernel subsystems: platform driver core, component framework, device tree graph/phandles, GPIO descriptors, regulators, runtime PM, regmap, regmap IRQ, IRQ domains, SoundWire, and optional USB Type-C mux/switch APIs.
- ALSA SoC APIs: components, DAIs, DAPM widgets/routes, controls, jack reporting, PCM params.
- Qualcomm/WCD helpers: `wcd-clsh-v2.h`, `wcd-common.h`, and `wcd-mbhc-v2.h`.
- Local header: `wcd939x.h` provides register definitions, SoundWire channel/port enums, `struct wcd939x_sdw_priv`, and SoundWire helper prototypes.

## Integration Points

- Device tree must provide reset GPIO, supplies, micbias/MBHC properties parsed by WCD common helpers, and `qcom,rx-device`/`qcom,tx-device` phandles for SoundWire child devices.
- The RX/TX SoundWire child drivers must populate `struct wcd939x_sdw_priv`, including regmap and channel information, before the parent component is fully useful.
- Regmap IRQ handling is bridged through a synthetic single-entry IRQ domain whose nested IRQ is triggered by SoundWire interrupt callbacks in the slave layer.
- `set_jack` starts/stops MBHC reporting through `wcd_mbhc_start()` and `wcd_mbhc_stop()`.
- Optional Type-C integration reports audio-mode plug/unplug events to MBHC and uses an orientation switch to request ground/mic swaps.
- DAI operations are thin wrappers around the SoundWire helper implementation compiled under `CONFIG_SND_SOC_WCD939X_SDW`.

## Risks

- The driver depends on strict power sequencing and many hardware-required delays; missed or reordered DAPM events can cause pops, failed PDM sync, or broken capture/playback paths.
- Micbias reference counting is manual and shared between DAPM and MBHC paths; imbalance can leave bias enabled, disabled too early, or in pull-up mode unexpectedly.
- `wcd939x_wcd_mbhc_calc_impedance()` temporarily disables FSM/surge settings and rewrites several MBHC registers; any early-return path must preserve restoration semantics.
- Variant-specific controls differ between WCD9390 and WCD9395. Invalid enum values are rejected, but exposing the wrong control set would allow unsupported modes.
- SoundWire port indexing assumes channel metadata is valid and port numbers map into `port_config[port_num - 1]`.
- IRQ lifetime is layered across regmap IRQs, a synthetic domain, SoundWire slave IRQ callbacks, and manually requested watchdog IRQs; cleanup ordering matters.
- Type-C analog mux behavior is conditional on graph topology and optional Kconfig support, so jack detection behavior may differ substantially between board designs.

## Test/Build Signals

- Build requires the ASoC WCD939x codec driver and the SoundWire companion support; otherwise the header stubs return `-EOPNOTSUPP` for DAI SoundWire operations.
- Useful compile signals include unresolved WCD helper APIs, SoundWire APIs, Type-C APIs under `CONFIG_TYPEC`, and register macro consistency with `wcd939x.h`.
- Runtime probe signals include successful regulator/reset acquisition, RX/TX phandle resolution, SoundWire TX initialization within 2 seconds, valid regmap acquisition from TX, IRQ chip registration, and ASoC component registration.
- Functional runtime signals are DAPM route activation for RX/TX paths, mixer controls toggling SoundWire port masks, MBHC jack/button/impedance reporting, and absence of watchdog IRQ failures during HPH/EAR enablement.
