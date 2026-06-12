# Research: sources/linux/sound/soc/codecs/wcd938x.c

## Purpose

`wcd938x.c` is the ASoC platform codec driver for Qualcomm WCD9380/WCD9385 audio codecs. It owns the high-level codec component that combines separate RX and TX SoundWire slave devices, registers the ASoC component and DAIs, programs analog/digital codec registers through the TX SoundWire regmap, and wires headset detection, microphone bias, class-H headphone power control, DAPM widgets, routes, ALSA controls, interrupts, GPIO/mux state, regulators, and runtime PM into one codec instance.

The file is not the SoundWire slave bus driver itself. Instead, it depends on the matching WCD938x SoundWire helper layer declared in `wcd938x.h` and binds the RX/TX slave components through the Linux component framework.

## Important APIs/Data Structures

- `struct wcd938x_priv` is the main driver state. It tracks RX/TX SoundWire devices, `struct wcd938x_sdw_priv *sdw_priv[NUM_CODEC_DAIS]`, the shared regmap, MBHC state/configuration, class-H controller, IRQ domain and regmap IRQ chip data, jack pointer, micbias and pullup reference counts, headphone mode, TX ADC modes, reset and US/EURO GPIO or mux state, PDM watchdog IRQs, compander enables, LDOH state, and flyback current-detect refcounting.
- `soc_codec_dev_wcd938x` is the ASoC component driver. It registers the codec controls, DAPM widgets/routes, probe/remove callbacks, `set_jack`, and endianness.
- `wcd938x_dais[]` defines two SoundWire DAIs: `wcd938x-sdw-rx` for playback with normal and fractional rates up to 192 kHz, and `wcd938x-sdw-tx` for capture up to 4 channels using 16-bit samples.
- `wcd938x_sdw_dai_ops` forwards `.hw_params`, `.hw_free`, and `.set_stream` into `wcd938x_sdw_hw_params()`, `wcd938x_sdw_free()`, and `wcd938x_sdw_set_sdw_stream()` on the per-direction SoundWire private state.
- `wcd938x_regmap_irq_chip`, `wcd938x_irqs[]`, `wcd_irq_chip`, and `wcd_domain_ops` bridge codec interrupt status/mask/clear registers into Linux IRQs through regmap-irq and a one-entry parent IRQ domain used by SoundWire out-of-band interrupt callbacks.
- `mbhc_cb` provides the WCD MBHC core with codec-specific operations for clocks, bias, button thresholds, micbias control, impedance calculation, ground detection, moisture detection, pull-downs, and pull-ups.
- `wcd_mbhc_fields[]` maps generic MBHC field identifiers to WCD938x registers and masks.
- The many `snd_kcontrol_new`, `soc_enum`, DAPM widget, and DAPM route arrays expose gain controls, ADC modes, headphone modes, companders, LDOH, impedance reporting, TX/RX muxes, micbias widgets, ADC/DMIC switches, DACs, PAs, and AIF endpoints to ASoC.

## Control Flow

Platform probe begins in `wcd938x_probe()`. It allocates `wcd938x_priv`, initializes the micbias mutex and `wcd_common` fields, parses device-tree/regulator/GPIO/mux/MBHC data in `wcd938x_populate_dt_data()`, collects `qcom,rx-device` and `qcom,tx-device` component matches in `wcd938x_add_slave_components()`, toggles hardware reset with `wcd938x_reset()`, registers a component master, and enables autosuspended runtime PM.

Component binding happens in `wcd938x_bind()`. It binds all RX/TX SoundWire child components, resolves their devices from OF nodes, stores their `wcd938x_sdw_priv` pointers, records the TX `sdw_slave`, adds runtime-PM device links so the TX CSR interface is kept available for RX and parent users, takes the shared regmap from the TX slave, initializes regmap IRQ handling, assigns the synthetic slave IRQ domain to both SoundWire children, applies micbias voltage data, and registers the ASoC component plus DAIs.

ASoC codec probe is `wcd938x_soc_codec_probe()`. It waits up to two seconds for the TX SoundWire slave to finish initialization, attaches the regmap to the component, resumes runtime PM, reads the efuse variant ID, allocates class-H state, runs the hardware initialization script in `wcd938x_io_init()`, configures codec interrupts as edge-triggered, fetches PDM watchdog virtual IRQs, requests and disables those IRQs until DAPM paths need them, installs WCD9380- or WCD9385-specific controls, and initializes MBHC.

Playback/capture stream setup flows through the ASoC DAI callbacks into the SoundWire helper module. DAPM events then program the actual codec paths: RX clock enable, HPHL/HPHR DAC setup, ear and AUX DAC routing, headphone/AUX/ear PA sequencing, DMIC clocks, ADC clocks and TX modes, and micbias or pullup transitions. These event handlers include hardware-mandated sleeps, class-H mode transitions, watchdog IRQ enable/disable, flyback current-detect reference tracking, compander state, and register bit sequencing.

Headset detection is delegated to the shared WCD MBHC core but uses local callbacks. `wcd938x_mbhc_init()` obtains regmap IRQ virtual IRQs for MBHC events, calls `wcd_mbhc_init()`, and adds impedance/type controls. Impedance calculation saves MBHC registers, temporarily disables the MBHC FSM and surge protection, performs left and right z-detect ramps over selectable ranges, applies efuse calibration, detects mono versus stereo plugs, restores hardware state, and re-enables any fields it disabled.

Removal unwinds in reverse: `wcd938x_soc_codec_remove()` deinitializes MBHC, frees watchdog IRQs, and frees class-H state; `wcd938x_unbind()` unregisters the component, removes device links, drops RX/TX device references, and unbinds children; `wcd938x_remove()` removes the component master, disables runtime PM, and deselects the mux if it was selected.

## Dependencies

- Linux kernel subsystems: platform driver, component framework, runtime PM, GPIO descriptor API, mux consumer API, regulator bulk enable API, IRQ domains, regmap, regmap-irq, SoundWire, and ASoC core/DAPM/control APIs.
- Local codec helpers: `wcd-clsh-v2.h` for class-H control, `wcd-common.h` for shared WCD data parsing and helpers, `wcd-mbhc-v2.h` for headset detection, and `wcd938x.h` for register definitions and SoundWire-private contracts.
- Device-tree data: compatible strings `qcom,wcd9380-codec` and `qcom,wcd9385-codec`, reset GPIO, optional `mux-controls` or `us-euro` GPIO, `qcom,rx-device`, `qcom,tx-device`, micbias/MBHC properties parsed by shared WCD helpers, and the four named supplies `vdd-rxtx`, `vdd-io`, `vdd-buck`, and `vdd-mic-bias`.
- A configured WCD938x SoundWire slave helper implementation is needed for the declared `wcd938x_sdw_*` stream functions to do real work; otherwise the header stubs return `-EOPNOTSUPP`.

## Integration Points

- A machine driver sees this file as an ASoC component with two SoundWire DAIs and codec controls/routes. Jack integration enters through `.set_jack`, which starts or stops the MBHC core.
- RX and TX SoundWire child drivers attach through `wcd_sdw_component_ops` and are matched by OF node, not by direct allocation in this file.
- The TX SoundWire device supplies the CSR regmap for the aggregate codec, so the parent and RX child are linked to the TX child for runtime PM ordering.
- SoundWire out-of-band interrupts from either slave are funneled to the synthetic IRQ domain and then to the regmap-irq chip, allowing MBHC and watchdog interrupt users to request normal Linux virtual IRQs.
- ALSA controls directly mutate cached driver fields for modes such as TX ADC mode, headphone mode, compander enable, and LDOH enable; DAPM event callbacks later translate those fields into register programming.

## Risks

- The driver is timing-sensitive. Many DAPM and initialization paths rely on fixed `usleep_range()` delays marked as hardware requirements; shortening, reordering, or moving these writes can cause pops, broken PA startup, missed impedance results, or unstable micbias behavior.
- TX and RX SoundWire component ordering is critical because the TX slave owns the CSR regmap. Missing device links, incomplete SoundWire enumeration, or a timeout in `wcd938x_soc_codec_probe()` prevents codec registration from completing correctly.
- Micbias state uses separate micbias and pullup reference counters. Bugs in balanced enable/disable paths can leave a bias enabled, drop a required pullup, or send incorrect MBHC notifications for MIC_BIAS_2.
- `flyback_cur_det_disable` is incremented by ear/AUX DAC enable paths and decremented by PA power-down paths. Unbalanced DAPM paths can leave flyback current detection disabled or re-enable it too early.
- The impedance path temporarily modifies MBHC, surge, pull-down, and test registers. Any early return or missed restoration would leave the jack-detection analog front end in a modified state.
- Variant-specific controls depend on the efuse ID. Unknown variants silently skip the WCD9380/WCD9385-specific control arrays, which may reduce user-visible controls while keeping the base codec alive.
- The synthetic IRQ domain is created with `irq_domain_create_linear(NULL, 1, ...)`; interrupt propagation depends on both SoundWire callbacks and regmap-irq setup using the same mapping.

## Test/Build Signals

- Build coverage should include `CONFIG_SND_SOC_WCD938X` and the matching WCD938x SoundWire helper configuration so the non-stub `wcd938x_sdw_*` functions are linked.
- Device-tree validation should check the compatible string, RX/TX phandles, reset GPIO, optional US/EURO mux or GPIO, supplies, and SoundWire child port mappings.
- Useful runtime signals are: no "soundwire device init timeout" during codec probe, successful component binding of both RX and TX slaves, successful regmap IRQ init, successful watchdog IRQ requests, and no MBHC initialization failure.
- Functional runtime checks should cover playback on HPHL/HPHR/AUX/ear paths, capture through ADC and DMIC paths, jack insertion/removal, button detection, impedance reads, mono/stereo detection, US/EURO swap, runtime suspend/resume, and stream setup/free through the SoundWire DAIs.
