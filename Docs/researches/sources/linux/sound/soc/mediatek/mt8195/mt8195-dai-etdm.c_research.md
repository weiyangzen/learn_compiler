# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-dai-etdm.c

## Purpose
- Implements MT8195 eTDM, HDMI TX, and DisplayPort TX DAI support.
- Handles TDM format setup, MCLK calculation and programming, channel mapping, cowork/sync relationships, DAPM routes, HDMI/DPTX mux controls, and runtime enable sequencing.

## Important APIs/Data Structures
- `struct etdm_con_reg` groups the six control registers for each ETDM instance.
- `struct mtk_dai_etdm_priv` stores format, clock mode, data mode, master/slave flags, inversion flags, slot settings, MCLK state, cowork source/slaves, disabled input channels, and enable reference count.
- `mt8195_etdm_rates[]` maps sample rates to ETDM hardware rate codes.
- `mtk_dai_etdm_driver[]` exposes `DPTX`, `ETDM1_IN`, `ETDM2_IN`, `ETDM1_OUT`, `ETDM2_OUT`, and `ETDM3_OUT`.
- DAPM controls and widgets define many AFE connection mixers (`O048` through `O095`), ETDM clock-source selection, HDMI/DPTX output muxes, HDMI channel muxes, ETDM input/output widgets, and clock supplies.
- `mt8195_dai_etdm_parse_of()` reads per-ETDM device-tree properties for always-on MCLK rate, multi-pin mode, cowork source, and disabled input channels.

## Control Flow
- Registration allocates an AFE sub-DAI group, attaches driver/control/widget/route tables, allocates private ETDM state for each ETDM DAI, aliases `DPTX` state to `ETDM3_OUT`, and parses device-tree configuration.
- Startup enables the relevant MCLK divider and audsys clock gate; cowork mode enables the master clock and every slave gate.
- Shutdown disables the same gates and divider in reverse logical order.
- `set_fmt()` records I2S, left/right justified, DSP_A, or DSP_B format plus LRCK/BCK inversion and master/slave mode.
- `set_tdm_slot()` stores slot count and LRCK width; `set_sysclk()` validates and stores requested MCLK frequency, source APLL, and direction.
- `hw_params()` computes rate, physical width, and channel count; cowork mode configures the master first, then each slave and its sync-source selection.
- Common ETDM configuration validates channels, bit width, BCK rate, format, channel count fixup, word length, and slave restrictions, then writes `CON0` and delegates to input or output configuration.
- ETDM input configuration sets AFIFO mode, LRCK width, multi-pin total channels, disabled output pairs, sample-rate fields for master mode, clock inversion, odd-channel handling, and LR swap bits.
- ETDM output configuration sets relatch domain, LRCK width, slave-mode delay behavior, sample-rate fields, relatch enable, and clock inversion.
- Trigger start/resume enables the master before cowork slaves; trigger stop/suspend disables slaves before the master. Enable state is protected by `afe_ctrl_lock` and an enable reference count.
- HDMI/DPTX-specific hw_params configures DPTX channel enable/count/word length, constrains DPTX channel layout to 2 or 8 channels, then reuses ETDM_OUT3 programming.

## Dependencies
- Uses `mt8195-afe-clk.h`, `mt8195-afe-common.h`, and `mt8195-reg.h` for clock IDs, private AFE state, DAI IDs, and register fields.
- Uses `mt8195_afe_fs_timing()` from `mt8195-afe-pcm.c` for AFIFO timing.
- Relies on MT8195 clock helpers for parent selection, rate setting, divider configuration, and clock enable/disable.
- Uses ASoC APIs for DAI operations, controls, DAPM, TDM slots, and sysclk negotiation.

## Integration Points
- Registered by `mt8195-afe-pcm.c` through `mt8195_dai_etdm_register()`.
- Machine-driver BE links bind to `ETDM1_IN_BE`, `ETDM2_IN_BE`, `ETDM1_OUT_BE`, `ETDM2_OUT_BE`, `ETDM3_OUT_BE`, and `DPTX_BE`.
- Device-tree properties under the AFE node customize ETDM multi-pin, cowork, disabled-channel, and always-on-MCLK behavior.
- DAPM routes connect ETDM interfaces to AFE interconnect nodes and HDMI/DPTX mux controls.
- `DPTX` and `ETDM3_OUT` intentionally share private state because both use ETDM_OUT3 hardware.

## Risks
- Cowork mode is stateful and index-sensitive; invalid or nested cowork sources are logged but can leave partial master/slave relationships.
- `cowork_slv_id[]` has a fixed size and `cowork_slv_count` is incremented without an explicit bounds check.
- ETDM1_OUT rejects standalone slave mode, but that constraint is enforced at hw_params time rather than when format is set.
- MCLK calculation requires an exact divisor from the selected APLL; unsupported requested rates fail late during sysclk or hw_params handling.
- High channel counts are rounded up to 4/8/16/24 for hardware programming, so channel-mask and multi-pin assumptions must match board wiring.
- `set_fmt()` contains a duplicated `default:` label in the format switch; this is a source-level defect that would be caught by compilation.
- DPTX and ETDM3_OUT sharing private data can couple independent users if both are exposed concurrently.

## Test/Build Signals
- Build success should catch syntax and duplicate-label problems in the large switch-based DAI operation code.
- Runtime tests should cover ETDM input/output at 44.1 kHz and 48 kHz families, high rates up to 384 kHz, 16/24/32-bit formats, and 2/4/8/16/24 channel configurations where supported.
- Board tests should exercise master, slave, multi-pin, cowork, disabled-channel, HDMI, and DPTX paths.
- Clock tests should verify sysclk requests produce exact MCLK dividers and that always-on MCLK properties configure clocks during DAI probe.
