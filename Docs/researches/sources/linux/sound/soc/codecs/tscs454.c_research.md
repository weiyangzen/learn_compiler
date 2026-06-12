# Research: sources/linux/sound/soc/codecs/tscs454.c

## Purpose
This file implements the Linux ASoC I2C codec driver for the Tempo Semiconductor TSCS454 audio codec. It registers three playback/capture DAIs, manages paged regmap access, exposes a large ALSA mixer/control surface, builds DAPM power and routing graphs, configures PLLs and sample clocks, tracks active audio interfaces, and caches/synchronizes DAC, speaker, and subwoofer coefficient RAM.

## Important APIs/Data Structures
- `struct tscs454` is the driver-private state: regmap, three `struct aif` entries, active-stream status and lock, PLL1/PLL2 state, internal-rate PLL owner, three coefficient RAM caches, selected system clock, selected clock source, and BCLK frequency.
- `struct pll` tracks PLL ID, user count, and lock; `reserve_pll()`, `free_pll()`, `pll_connected()`, and `pll_power_event()` integrate PLL usage with DAPM.
- `struct aif` stores DAI ID, clock-provider mode, and assigned PLL; `struct aifs_status` packs playback/capture activity bits for each DAI.
- `struct coeff_ram` stores a 3-byte-per-coefficient software cache, a synced flag, and a lock for DAC, speaker, or sub coefficient memory.
- `struct coeff_ram_ctl` wraps byte controls for coefficient RAM; `COEFF_RAM_CTL()` creates ALSA byte controls for biquad, prescale, bass/treble, 3D, and MBC coefficient blocks.
- `tscs454_regmap_cfg`, `tscs454_regmap_range_cfg`, and the readable/writable/volatile/precious callbacks describe 8-bit paged register access, excluding coefficient RAM read/write staging registers from normal cache behavior.
- `pll_ctls[]` maps supported PLL input frequencies to PLL1/PLL2 divider and timebase register sequences.
- `tscs454_snd_controls[]`, `tscs454_dapm_widgets[]`, and `tscs454_intercon[]` define user controls, power widgets, and audio routes.
- `tscs454_dais[]` exposes `tscs454-dai1` with up to 6 channels and `tscs454-dai2`/`tscs454-dai3` with up to 2 channels.

## Control Flow
I2C probe allocates `struct tscs454`, initializes regmap, AIFs, PLLs, locks, and coefficient caches, finds the first available clock among `xtal`, `mclk1`, and `mclk2`, falls back to BCLK if none is found, resets the codec, marks the regcache dirty, applies an initial routing/TDM patch, resets the page-select cache to page 0, and registers the ASoC component and three DAIs.

Component probe programs the PLL input source into `R_PLLCTL` and, for non-BCLK sources, immediately writes the PLL divider sequence selected from `pll_ctls[]`. When BCLK is the PLL source, `tscs454_set_sysclk()` receives the BCLK rate from the active DAI, verifies the selected BCLK input matches that DAI, stores the frequency, and reruns PLL setup.

Stream setup flows through DAI callbacks. `tscs454_set_dai_fmt()` records provider/consumer mode and programs I2S, left/right-justified, or DSP/TDM format plus clock polarity. TDM slot callbacks validate masks, slot counts, and slot widths and then program DAI1 TDM or DAI2/3 PCM slot registers. `tscs454_hw_params()` assigns PLL1 or PLL2 based on the sample rate family, reserves an internal-rate PLL on the first active stream, programs sample rate and word length, and marks the playback/capture stream active. `prepare()` applies provider mode immediately before stream start, and `hw_free()` clears activity and releases PLL users when interfaces become idle.

Coefficient RAM writes first update the software cache. If PLL lock status indicates the hardware path is available, `write_coeff_ram()` polls the coefficient status register, writes an address, then bulk-writes each 3-byte coefficient. On PLL power-up, `pll_power_event()` waits for lock and flushes any unsynced DAC, speaker, or sub coefficient cache.

## Dependencies
The file depends on Linux kernel device, clock, I2C, regmap, mutex, delay, and module APIs plus ALSA SoC component, DAI, PCM params, DAPM, control, and TLV helpers. It includes `tscs454.h` for all TSCS454 register, field, virtual-address, and value macros used by the regmap, controls, DAPM graph, PLL code, and DAI setup.

## Integration Points
- Device-tree matching uses compatible string `"tempo,tscs454"`; legacy I2C matching uses `"tscs454"`.
- Optional clocks are requested by name in priority order: `xtal`, `mclk1`, `mclk2`; if all are absent, BCLK is used as the PLL source.
- Machine drivers integrate through the three DAI names, standard DAI ops (`set_sysclk`, `set_bclk_ratio`, `set_fmt`, `set_tdm_slot`, `hw_params`, `hw_free`, `prepare`), and the exported rates/formats.
- ALSA control integration exposes clock controls, input/output muxes, volumes, ALC/noise gate, DMIC, DAC/speaker/sub processing, EQ/MBC/CLE/limiter/expander/effects controls, and byte controls for coefficient RAM.
- DAPM routes connect DAI playback inputs through channel muxes to DAC, headphone, line out, speaker, and sub paths, and connect analog/DMIC capture paths back to DAI outputs. PLL supplies are conditional on tracked PLL users.

## Risks
- `free_pll()` decrements an unsigned user counter without underflow checks, so mismatched stream lifecycle paths could make DAPM think a PLL is permanently in use.
- `tscs454_hw_params()` reserves PLL users before later setup can fail; if `set_aif_fs()` or sample-format programming fails, this function exits without rolling back those reservations.
- Coefficient RAM selection depends on substring matching control names for `"DAC"`, `"Speaker"`, or `"Sub"`; renaming controls can break RAM routing.
- `write_coeff_ram()` tests the raw status register for zero rather than masking a specific busy bit, so unrelated status bits would be treated as busy.
- `pll_power_event()` waits a fixed 20 ms and then synchronizes coefficient RAM without explicitly verifying individual PLL lock bits.
- Supported PLL inputs are limited to exact frequencies present in `pll_ctls[]`; unsupported board clock rates fail at runtime.
- TDM mask validation uses `(1 << slots)`, so very large `slots` values would be unsafe, though accepted slot counts are later restricted.

## Test/Build Signals
Build success depends on the `tscs454.h` register/value namespace matching every macro used in this file and on kernel ASoC/regmap APIs. Runtime probe signals include successful regmap initialization, optional clock discovery, reset write, patch registration, and component registration. Stream tests should cover all three DAIs, playback and capture activity tracking, BCLK-sourced PLL setup, supported sample rates from 8 kHz through 96 kHz, supported word widths, TDM slot validation, provider/consumer clocking, and cleanup after failed `hw_params()`. Control tests should exercise representative mixer controls and coefficient RAM get/put paths before and after PLL power-up to confirm cache synchronization.
