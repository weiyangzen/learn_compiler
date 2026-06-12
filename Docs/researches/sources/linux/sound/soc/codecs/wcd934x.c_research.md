# Research: sources/linux/sound/soc/codecs/wcd934x.c

## Purpose
This file implements the Qualcomm WCD934x ASoC codec driver. It registers SLIMbus playback and capture DAIs, exposes mixer and volume controls, builds the DAPM audio graph, manages MCLK/sysclk and analog bias sequencing, configures SLIMbus port streams, handles codec-side SLIMbus port interrupts, initializes MBHC headset detection, supports headphone impedance detection, controls MICBIAS and DMIC clocks, and binds to the `wcd934x-codec` platform child created by the WCD934x MFD core.

## Important APIs/Data Structures
- `struct wcd934x_codec` is the main driver state: parent regmaps, SLIMbus devices, external clock, Class-H controller, ASoC component, channel tables, DAI stream data, version/rate state, port routing state, DMIC counters, compander state, MBHC state, and micbias reference counters.
- `struct wcd934x_slim_ch` describes a logical SLIMbus channel with channel number, port number, bit shift, and list linkage.
- `struct wcd_slim_codec_dai_data` stores each DAI's selected SLIMbus channels, `slim_stream_config`, and allocated `slim_stream_runtime`.
- `wcd934x_tx_chs[]` and `wcd934x_rx_chs[]` define static TX and RX port mappings; RX ports are offset by `WCD934X_RX_START`.
- `sr_val_tbl[]` maps PCM sample rates to codec register encodings.
- `wcd_mbhc_fields[]` maps generic MBHC field IDs onto WCD934x registers and masks for the shared `wcd-mbhc-v2` framework.
- `wcd934x_slim_dais[]` defines seven DAIs: four playback interfaces and three capture interfaces with supported rates, formats, and channel counts.
- `wcd934x_snd_controls[]` exposes ALSA controls for analog/digital gain, HPF cutoff, headphone mode, IIR filters, and compander switches.
- `wcd934x_dapm_widgets[]` and `wcd934x_audio_map[]` define the codec's DAPM graph for SLIM RX/TX, interpolators, IIRs, DMIC/AMIC ADC paths, decimators, DACs, headphone/ear/lineout/speaker paths, MCLK, MICBIAS, and supplies.
- `wcd934x_component_drv` connects the driver to ASoC component callbacks: probe, remove, `set_sysclk`, controls, DAPM widgets/routes, jack setup, and endianness.

## Control Flow
Platform probe allocates `struct wcd934x_codec`, obtains shared MFD data from the parent, stores the main regmap, external clock, and SLIMbus device, initializes mutexes and common micbias metadata, parses codec-specific data, creates an interface-device regmap from the `slim-ifc-dev` phandle, registers cleanup for the interface device, sets the default MCLK encoding to 9.6 MHz, copies static RX/TX channel tables, requests the SLIMbus interrupt, optionally registers an MCLK clock provider, and finally registers the ASoC component and DAIs.

Component probe initializes the ASoC regmap, allocates Class-H state, sets the default headphone mode, performs hardware init, enables efuse sensing, reads version information, initializes all DAI channel lists, parses micbias/DMIC defaults, programs initial MICBIAS voltages and DMIC drive, and initializes MBHC. Component removal deinitializes MBHC and frees the Class-H controller.

Playback/capture setup flows through DAI ops. `hw_params()` programs playback interpolator rates or capture decimator rates, validates sample width, stores the stream rate and bit width, and calls `wcd934x_slim_set_hw_params()` to build the SLIMbus stream configuration and program interface-device port/channel registers. `trigger()` prepares/enables or disables/unprepares the SLIMbus runtime. `hw_free()` releases the channel list array.

DAPM controls the hardware power sequence. MCLK supply events enable the external clock, analog bias, precharge, MCLK routing, FS counter, and SIDO input source with reference counting. Interpolator, mix-path, DAC, PA, DMIC, decimator, ADC, and MICBIAS widgets program clocks, resets, gain latches, Class-H states, PA mute/OCP, HPF transitions, DMIC clock dividers, and micbias reference counts at their event points.

Routing controls maintain DAI-to-port lists. SLIM RX mux controls add or remove RX ports from playback DAI channel lists, and SLIM TX mixer controls add or remove TX ports from capture DAI channel lists. Channel-map callbacks fill channel numbers for the selected ports.

MBHC initialization resolves parent regmap IRQ virtual IRQs, registers callbacks with the shared MBHC core, and adds impedance/type controls. Jack setup starts or stops MBHC. Impedance measurement temporarily reprograms MBHC/zdet registers, performs left and right ramp measurements, applies efuse calibration, determines mono/stereo type, and restores saved registers.

## Dependencies
- Linux kernel subsystems: platform driver, SLIMbus, regmap, regmap IRQ through parent data, clocks and clock providers, device tree, threaded IRQs, mutexes, managed allocation, and cleanup helpers.
- ASoC APIs: component drivers, DAIs, DAPM, controls, TLV scales, PCM parameters, and jack callbacks.
- Qualcomm audio helpers: `wcd-clsh-v2`, `wcd-common`, `wcd-mbhc-v2`, WCD934x MFD register/data headers, and `dt-bindings/sound/qcom,wcd934x.h` DAI IDs.
- The parent WCD934x MFD device must provide `struct wcd934x_ddata`, the main regmap, external clock, IRQ domain data, and the parent SLIMbus device.

## Integration Points
- The driver binds to the `wcd934x-codec` platform child and consumes parent MFD resources instead of probing the physical device directly.
- Machine drivers interact through ASoC DAIs named `wcd934x_rx1`, `wcd934x_tx1`, `wcd934x_rx2`, `wcd934x_tx2`, `wcd934x_rx3`, `wcd934x_tx3`, and `wcd934x_rx4`.
- Device tree integration includes the `slim-ifc-dev` phandle, parent `clock-frequency` and `clock-output-names`, optional `qcom,dmic-sample-rate`, and shared WCD micbias/MBHC properties parsed by helper functions.
- The codec-side SLIMbus interface regmap programs RX/TX port configuration, watermarks, multi-channel payload masks, interrupt enables, status, and clears.
- MBHC integrates through regmap IRQ virtual IRQs, shared callback tables, jack registration, micbias events, PA off events, and exported HPH type/impedance controls.
- Class-H integration coordinates ear, headphone, and lineout DAC/PA transitions through `wcd_clsh_ctrl_set_state()`.

## Risks
- `wcd934x_slim_set_hw_params()` allocates `cfg->chs` every `hw_params()` call and only frees it in `hw_free()` or local error paths; repeated parameter setup without the expected ALSA lifecycle could leak or replace the pointer.
- `wcd934x_hw_free()` frees `sconfig.chs` but does not set it to `NULL`, which can make accidental repeated free paths harder to reason about.
- `wcd934x_slim_set_hw_params()` assigns `dai_data->sruntime = slim_stream_allocate(...)` but does not check for an error pointer or NULL before later `slim_stream_prepare()` and `slim_stream_enable()` calls.
- `__wcd934x_cdc_mclk_enable(false)` returns early when SoundWire clock is enabled, before `clk_disable_unprepare()`, which is intentional for shared clocking but makes reference balance dependent on SoundWire state.
- Port routing state is maintained in lists by mixer/mux callbacks; busy-port checks prevent duplication, but unusual control sequences can leave ALSA-visible routing and list membership tightly coupled.
- Several event handlers enforce hardware timing with fixed sleeps; regressions in event ordering or missed error returns can create pops, clock glitches, or unreliable MBHC/impedance measurements.
- `wcd934x_codec_enable_dmic()` decrements per-DMIC-pair counters on power-down without guarding underflow, so mismatched DAPM event balance would corrupt the clock reference count.
- The driver logs some expected detection outcomes with `dev_err()`, which may be noisy during normal impedance or plug-type detection.

## Test/Build Signals
- Build coverage requires ASoC, SLIMbus, regmap, clock provider, IRQ, OF, and Qualcomm WCD helper headers and configuration.
- Probe-time runtime logs should show version detection after efuse sensing and should report failures for missing `slim-ifc-dev`, interface regmap allocation, SLIM IRQ lookup/request, Class-H allocation, micbias parsing, and MBHC initialization.
- PCM tests should exercise all playback DAIs at integer and fractional rates, capture DAIs at supported integer rates, invalid rates and sample widths, channel-map setup, and start/stop trigger cycles.
- Routing tests should toggle SLIM RX muxes and SLIM TX mixers, verify port-busy rejection, and confirm channel lists drive the expected SLIMbus port masks.
- DAPM tests should cover headphone, ear, lineout, speaker, AMIC, DMIC, IIR, MICBIAS, and MCLK paths while checking register writes, reference counts, and required delay-sensitive sequencing.
- IRQ tests should inject or observe SLIMbus overflow, underflow, and port-closed status bits and confirm rate-limited logging, interrupt masking on flow errors, and clear register writes.
- MBHC tests should cover jack start/stop, button thresholds, micbias voltage adjustment, impedance reads, mono/stereo classification, and HPH PA off notifications.
