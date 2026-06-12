# Research: sources/linux/sound/soc/codecs/wcd937x.c

## Purpose

This file is the main ASoC component and platform driver for Qualcomm WCD9370/WCD9375 codecs. It assembles the SoundWire RX/TX slave components exposed by `wcd937x-sdw.c`, registers the codec component and DAIs, defines mixer controls and DAPM routes, initializes MBHC headset detection, manages micbias and Class-H/PA state, and installs a regmap IRQ layer over the codec's digital interrupt registers.

The file owns the high-level codec behavior: reset GPIO handling, regulator enablement, device tree parsing, component master binding, runtime PM setup, per-widget power sequencing, jack detection, impedance calculation, and ALSA DAI callbacks.

## Important APIs/Data Structures

- `struct wcd937x_priv` is the central runtime state. It stores RX/TX SoundWire device pointers, `sdw_priv[]` for playback and capture DAIs, the shared regmap, component device nodes, MBHC objects/configuration, IRQ domains/chips, jack state, micbias reference counts, Class-H state, compander flags, GPIOs, and clock reference counters.
- `wcd937x_supplies[]` lists required regulators: `vdd-rxtx`, `vdd-px`, `vdd-mic-bias`, and `vdd-buck`.
- `wcd_mbhc_fields[]` maps generic MBHC register functions to WCD937x register addresses and masks.
- `wcd937x_irqs[]` and `wcd937x_regmap_irq_chip` describe 20 codec interrupts across three digital interrupt status registers.
- DAPM event functions such as `wcd937x_codec_hphl_dac_event()`, `wcd937x_codec_enable_hphl_pa()`, `wcd937x_codec_enable_adc()`, `wcd937x_enable_req()`, and `wcd937x_codec_enable_micbias()` implement register-level power sequencing.
- `wcd937x_connect_port()` maps ALSA controls to SoundWire `port_config` channel masks and `master_channel_map` slots.
- MBHC callback table `mbhc_cb` connects the common MBHC core to WCD937x-specific micbias, impedance, moisture, ground detection, and pull-up/down controls.
- `soc_codec_dev_wcd937x` registers the component controls, DAPM widgets/routes, jack callback, probe/remove callbacks, and endian flag.
- `wcd937x_dais[]` exposes `wcd937x-sdw-rx` playback and `wcd937x-sdw-tx` capture DAIs.
- `wcd937x_comp_ops` provides component master bind/unbind hooks for composing the platform codec with its SoundWire child devices.

## Control Flow

Platform probe begins in `wcd937x_probe()`. It allocates `struct wcd937x_priv`, initializes the micbias mutex and common micbias metadata, acquires reset and optional US/EU headset GPIOs, enables all required regulators, parses micbias and MBHC device-tree data, records MBHC defaults, adds RX/TX SoundWire component matches from `qcom,rx-device` and `qcom,tx-device`, toggles reset, registers as a component master, and enables autosuspended runtime PM.

Aggregate binding happens in `wcd937x_bind()`. It waits briefly for SoundWire children, calls `component_bind_all()`, resolves RX/TX SoundWire devices from their OF nodes, stores their driver data in `sdw_priv[AIF1_PB]` and `sdw_priv[AIF1_CAP]`, records the TX `sdw_slave`, and creates device links so the TX CSR SoundWire device remains available for RX and platform codec access. It adopts the TX slave regmap, creates a one-entry nested IRQ domain plus a regmap IRQ chip, shares that IRQ domain with both SoundWire private structures, programs micbias voltages, and registers the ASoC component plus both DAIs.

Component probe runs later in `wcd937x_soc_codec_probe()`. It waits up to five seconds for TX SoundWire initialization, attaches the regmap to the component, resumes runtime PM, validates the chip ID as WCD9370 or WCD9375, allocates Class-H control state, performs codec IO initialization from efuses, configures all interrupts as edge-triggered, obtains PDM watchdog IRQs, requests and disables watchdog IRQ handlers, conditionally adds WCD9375-only ADC3/DMIC widgets and routes, then initializes MBHC and impedance/headphone-type controls.

PCM setup enters through `wcd937x_codec_hw_params()`, which selects RX or TX `sdw_priv` by DAI ID and delegates to `wcd937x_sdw_hw_params()`. `.hw_free` removes the SoundWire slave from the stream, `.set_stream` stores the stream runtime pointer, and `.get_channel_map` exposes the accumulated master channel map to ASoC/SoundWire callers.

DAPM power transitions drive most runtime register changes. RX DAC/PA events enable digital and analog clocks, configure Class-H states, compander bits, headphone/ear/aux PA delays, supplies, and PDM watchdog IRQs. TX ADC/DMIC paths enable analog/digital clocks, request controls, and mic input selections. Micbias DAPM supplies call `wcd937x_micbias_control()` with reference counting and MBHC event notifications.

MBHC init maps regmap IRQs to common MBHC interrupt IDs, calls `wcd_mbhc_init()`, and adds impedance/headphone type controls. MBHC impedance calculation saves register state, disables interfering hardware, performs one or two impedance-detection ramps for left and right channels, applies efuse calibration, detects mono/stereo conditions, and restores the saved state.

Remove/unbind reverses registration: component remove deinitializes MBHC, frees watchdog IRQs, and frees Class-H state; master unbind unregisters the component, removes device links, unbinds SoundWire children, destroys the micbias mutex, and drops device references. Platform remove removes the component master and disables runtime PM.

## Dependencies

- ASoC core: component drivers, DAI drivers, DAPM widgets/routes, controls, jack callbacks, PCM hw params, and TLV volume declarations.
- SoundWire core through `struct wcd937x_sdw_priv`, `sdw_stream_remove_slave()`, and SoundWire device lookup by OF node.
- Regmap and regmap IRQ: shared CSR access, nested IRQ domain creation, interrupt masking/clearing, and virq lookup.
- Common Qualcomm WCD helpers: `wcd-common.h`, `wcd-clsh-v2.h`, and `wcd-mbhc-v2.h` supply micbias parsing, Class-H state control, headset detection, impedance APIs, and common event names.
- GPIO, regulator, platform device, component framework, device links, runtime PM, and OF phandle parsing.
- The companion source/header files `wcd937x-sdw.c` and `wcd937x.h` provide SoundWire registration, register definitions, channel IDs, and exported stream setup.

## Integration Points

- The platform device is matched by `qcom,wcd9370-codec` or `qcom,wcd9375-codec` and must reference RX/TX SoundWire child devices via `qcom,rx-device` and `qcom,tx-device`.
- The TX SoundWire slave provides the regmap used for all codec CSR access; component binding and device links enforce that relationship.
- ALSA controls such as `HPHL Switch`, `ADC1 Switch`, `MBHC Switch`, and compander switches configure SoundWire port masks that `wcd937x-sdw.c` later consumes in `.hw_params`.
- The common MBHC core calls back into this file for micbias, impedance, moisture, ground detect, and pull-down behavior.
- Machine drivers interact through the registered DAIs, jack callback, DAPM graph, volume controls, and channel-map callback.
- SoundWire interrupt callbacks in the slave driver inject events into the IRQ domain and regmap IRQ chip created here.

## Risks

- `wcd937x_micbias_control()` handles `MICB_PULLUP_DISABLE` by incrementing `pullup_ref[micb_index]` when it is positive, then checking for zero. That looks like a reference-counting bug that could prevent pull-up disable from taking effect.
- Several DAPM event paths use fixed `usleep_range()` delays and status bits such as `HPH_PA_DELAY` and `HPH_COMP_DELAY`; incorrect sequencing can cause audible artifacts, missed watchdog enable/disable windows, or power leakage.
- The TX regmap is mandatory because all codec CSR access routes through the TX SoundWire device. If TX enumeration is delayed beyond the five-second component-probe timeout, codec registration fails.
- `wcd937x_set_compander()` assumes playback `sdw_priv[AIF1_PB]` is present and that `mc->reg` is a valid channel index.
- `wcd937x_get_swr_port()` stores and reads `port_enable[portidx]`, where `portidx` is a one-based SoundWire port number. The array is sized by channel IDs, not ports, so it works with current small port numbers but is semantically easy to misuse.
- Many error paths in component probe log watchdog IRQ request failures but continue. Later DAPM code still enables/disables those IRQ numbers.
- WCD9375 route data contains a duplicated `ADC3_OUTPUT` to `ADC3_MIXER` route, which is probably harmless but may indicate copy/paste drift.
- The IRQ domain is created with `irq_domain_create_linear(NULL, 1, ...)`; lifetime and association are minimal and depend on devm-managed regmap IRQ setup plus later component teardown.
- MBHC impedance calculation prints some measurement details through `dev_err()`, which may be noisy during normal impedance detection.

## Test/Build Signals

- Build coverage requires both the platform codec driver and SoundWire helper side to be enabled, because DAI callbacks call `wcd937x_sdw_hw_params()` and use `struct wcd937x_sdw_priv`.
- Probe success should show regulator acquisition, valid `qcom,rx-device`/`qcom,tx-device` component matching, SoundWire child binding, valid chip ID from `WCD937X_DIGITAL_EFUSE_REG_0`, ASoC component registration, and MBHC init.
- Runtime audio tests should cover playback on HPHL/HPHR/EAR/AUX, capture on ADC1/ADC2 and WCD9375 ADC3/DMIC paths, compander enable/disable, SoundWire channel map reporting, and `.hw_free` stream removal.
- Jack tests should cover `set_jack`, MBHC start/stop, button threshold programming, micbias ramping, impedance controls, US/EU GPIO swap, moisture detection, and mono/stereo classification.
- PM tests should verify autosuspend behavior with TX/RX device links and SoundWire regcache synchronization from the slave driver.
- Interrupt tests should exercise MBHC interrupts, PDM watchdog IRQs, and interrupt clear behavior through the regmap IRQ chip.
