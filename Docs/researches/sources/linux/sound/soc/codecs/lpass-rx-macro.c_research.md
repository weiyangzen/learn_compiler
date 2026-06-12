# Research: sources/linux/sound/soc/codecs/lpass-rx-macro.c

## Purpose
Implements the Qualcomm LPASS RX macro ASoC component. It manages RX playback paths, echo capture, interpolators, sidetone IIRs, companders, soft clipping, Class-H control, version-specific register layouts, clocks, runtime PM, power domains, and a generated MCLK output.

## Important APIs/Data Structures
`struct rx_macro` is the central state: it tracks component/regmap pointers, clocks, power domains, codec version, version-specific RX register strides, active DAI channel masks/counts, bit widths, MCLK/main-clock users, Class-H users, compander/softclip/AUX HPF modes, and the exported clock hardware. Register macros cover top-level RX, clock/reset, input muxes, Class-H, BCL, interrupts, RX path blocks, companders, sidetone IIR/SRC, echo reference, ASRC, and DSD. `rx_defaults`, `rx_pre_2_5_defaults`, and `rx_2_5_defaults` seed regmap caches. DAI definitions expose four playback DAIs and one echo capture DAI. Controls cover volumes, RX-to-AIF muxes, compander switches, headphone/ear/HD2 modes, softclip, AUX HPF, IIR gains, and IIR filter coefficient bytes.

## Control Flow
`rx_macro_probe()` reads OF match flags, gets clocks, optionally gets `npl`, attaches LPASS power domains, maps MMIO, reads the global codec version, selects register stride/default tables, creates the regmap, enables initial clocks, resets/enables the SWR clock block, registers the ASoC component/DAIs, enables runtime PM, and registers `lpass-rx-mclk`. Component probe initializes the regmap, programs default RX path delay/DC settings, then adds version-specific controls/widgets. Stream `hw_params()` maps playback sample rates into interpolator register values based on active DAPM mux/channel state. DAPM events enable MCLK, interpolator clocks, DSM clocks, Class-H, companders, softclip, AUX HPF, sidetone path clocks, and echo reference paths. Runtime suspend makes regmap cache-only and disables fsgen/npl/mclk; resume re-enables them and syncs the cache.

## Dependencies
Depends on platform devices, device tree match data, MMIO regmap, ASoC component/DAI/DAPM/control APIs, ALSA PCM params, common clock framework and clock providers, runtime PM, LPASS macro common helpers, and optional LPASS power domains. It also depends on another macro driver or platform setup calling `lpass_macro_set_codec_version()` before RX probe selects its versioned layout.

## Integration Points
Machine drivers connect to DAIs `rx_macro_rx1` through `rx_macro_rx4` for playback and `rx_macro_echo` for echo capture. DAPM exposes endpoints `HPHL_OUT`, `HPHR_OUT`, `AUX_OUT`, RX AIF inputs, TX decoder inputs, IIRs, SRCs, and RX MIX echo muxes. Device tree compatibles include several Qualcomm SoCs, with match data indicating whether `npl` is required. The driver exports an OF clock provider named `lpass-rx-mclk` derived from `npl` or `mclk`.

## Risks
Probe requires a supported global codec version; if the version remains unknown, probe fails. `clk_set_rate(rx->npl, MCLK_FREQ)` and several enable/disable paths operate on `rx->npl` even though `npl` is optional for some compatibles, so non-NPL configurations need careful validation. Active channel counts are incremented in mux put operations and can overcount if the same RX port is repeatedly assigned to the same AIF without a matching clear. Several reference counters are manually maintained, so DAPM imbalance can leave clocks enabled or underflow counters. Version-specific register access tables must stay synchronized with the default tables and stride arithmetic.

## Test/Build Signals
Build signals include successful compilation against ASoC, regmap MMIO, runtime PM, clock-provider, and `lpass-macro-common` symbols. Probe-time signals include successful clock lookup, power-domain attach, supported codec version, regmap initialization with versioned defaults, component/DAI registration, runtime PM enablement, and MCLK clock-provider registration. Runtime signals include correct playback rates from 8 kHz to 384 kHz, echo capture at supported rates, correct channel maps from RX mux selections, clean suspend/resume regcache sync, and balanced clock/reference counters through DAPM path enable/disable cycles.
