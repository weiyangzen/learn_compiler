# Research: sources/linux/sound/soc/codecs/arizona.c

## Purpose

This file provides shared ALSA SoC support for Wolfson/Cirrus Arizona-class codecs. It is not a complete codec driver by itself; it exports common helpers used by chip-specific Arizona codec drivers for DAPM event handling, mixer and rate enumerations, GPIO and mono-route setup, speaker thermal protection, clock and FLL programming, DAI operations, DVFS, output modes, coefficient validation, and audio device-tree platform data parsing.

## Important APIs/Data Structures

- Exported initialization helpers include `arizona_init_common()`, `arizona_init_vol_limit()`, `arizona_init_spk()`, `arizona_init_spk_irqs()`, `arizona_free_spk_irqs()`, `arizona_init_mono()`, `arizona_init_gpio()`, `arizona_init_dai()`, and `arizona_init_fll()`.
- Exported DAPM/event helpers include `arizona_in_ev()`, `arizona_out_ev()`, `arizona_hp_ev()`, `arizona_anc_ev()`, `arizona_clk_ev()`, and `arizona_dvfs_sysclk_ev()`.
- Exported clock and DAI APIs include `arizona_set_sysclk()`, `arizona_set_fll_refclk()`, `arizona_set_fll()`, `arizona_dai_ops`, and `arizona_simple_dai_ops`.
- Shared control data includes `arizona_mixer_texts`, `arizona_mixer_values`, `arizona_mixer_tlv`, sample-rate/rate enum tables, ISRC/ASRC enums, ANC enums, ramp enums, voice-trigger controls, and ADSP2 rate controls.
- Internal `struct arizona_fll_cfg` holds calculated FLL dividers and fractional-N parameters (`n`, `theta`, `lambda`, `refdiv`, `outdiv`, `fratio`, `gain`).

## Control Flow

Initialization code adds optional DAPM widgets/routes and register defaults based on platform data and chip type. Speaker setup installs OUT4 widgets and thermal IRQ handlers. Mono setup adds right-output routes from left-output sources where requested. GPIO setup maps GPIOs into DAPM supply widgets.

DAPM event paths stage analog state transitions. Input events mute/unmute ADC paths and coordinate volume-update bits once all pending inputs are active. Output and headphone events aggregate required power-up/power-down delays and update output enable bits, while headphone handling respects HPDET clamp state. Speaker events additionally block enablement after thermal shutdown status.

Clock and stream setup are centered on `arizona_set_sysclk()`, `arizona_hw_params_rate()`, and `arizona_hw_params()`. Runtime constraints are selected from SYSCLK or ASYNCCLK. Hardware parameters compute sample-rate selector values, BCLK/LRCLK divisors, frame width, TDM slot mapping, and temporarily disable AIF TX/RX when a live AIF configuration must be rewritten.

The FLL path validates requested reference/output clocks, calculates ref dividers, FRATIO, fractional-N fields, output divider, and gain, writes the ref/sync FLL register blocks, enables needed MCLKs/runtime PM, and polls raw interrupt status for lock.

## Dependencies

This file depends on the Arizona MFD core/regmap definitions, ALSA SoC component/DAPM/DAI APIs, Linux regulator and clk APIs, runtime PM, IRQ helpers from the Arizona MFD layer, platform data in `struct arizona`, and register definitions from the Arizona headers. It also interacts with ADSP support through shared controls and `wm_adsp`-related declarations in the companion header.

## Integration Points

Chip-specific Arizona codec drivers call these exported helpers to assemble their component drivers and DAI operations. Machine drivers indirectly exercise this file through ALSA controls, DAPM graph transitions, DAI `set_fmt`/`hw_params`/`set_sysclk` calls, and FLL clock configuration. Device-tree properties parsed by `arizona_of_get_audio_pdata()` populate the MFD platform data that later controls mono routing, output modes, input settings, and volume limits.

## Risks

Clock programming is sensitive to invalid or active-state transitions; `arizona_dai_set_sysclk()` blocks clock changes on active DAIs, but FLL reconfiguration can still warn about synchronizer changes on an active FLL. The DAPM delay aggregation relies on matching pre/post event pairs. FLL math intentionally rounds large denominators, so extreme clock plans may lose precision. Coefficient writes reject unstable EQ/LHPF settings, but callers still need correct endian-sized byte controls. Speaker thermal handling disables outputs on shutdown, so missing IRQ wiring may leave protection only to status checks during enable.

## Test/Build Signals

Useful build signals are successful compilation of Arizona codec drivers that include this shared object and no unresolved exported symbols. Runtime signals include DAI format/rate setup succeeding for expected rates, FLL lock messages without timeout warnings, DAPM power transitions completing without `-EINVAL`/`-EBUSY`, speaker thermal IRQs logging only under fault conditions, and ALSA mixer controls exposing the shared enum/TLV controls.
