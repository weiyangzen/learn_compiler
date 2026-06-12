# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-adda.c

## Purpose
Implements the MT8186 ADDA and AP DMIC DAI support, including mixer controls, DAPM widgets/routes, MTKAIF and DMIC setup, ADDA GPIO events, high-rate clock routing, and hardware-parameter programming for playback and capture.

## Important APIs/Data Structures
- `struct mtk_afe_adda_priv` stores current downlink and uplink rates for high-resolution DAPM route decisions.
- ADDA mixer controls connect DL memifs, ADDA UL, gain outputs, PCM captures, and SRC outputs to `ADDA_DL_CH1/CH2`.
- DAPM widgets include ADDA enable supplies, playback/capture supplies, `AUD_PAD_TOP`, `ADDA_MTKAIF_CFG`, `AP_DMIC_EN`, `ADDA_FIFO`, `ADDA_UL_Mux`, AP DMIC input, and clock supplies.
- DAPM routes connect memory interfaces to ADDA playback, MTKAIF or AP DMIC capture to ADDA UL mux, and high-resolution ADC/DAC clocks through `top_mux_audio_h`.
- User controls include `ADDA_DL_GAIN` and `MTKAIF_DMIC Switch`.
- `mtk_dai_adda_hw_params()` programs DL SRC, gain, SDM, auto reset, UL IIR coefficients, voice mode, MTKAIF data mode, and AP DMIC mode.
- `mt8186_dai_adda_register()` registers DAI drivers and shares ADDA private data with AP DMIC.

## Control Flow
DAPM power events request ADDA pins through the GPIO API, program pad-top or MTKAIF configuration, and delay before pin disable on power-down. Capture setup can switch MTKAIF into DMIC mode and configure digital mic clocks. During `hw_params`, playback stores the rate, configures DL input/output mode and SDM behavior, while capture stores the UL rate, writes IIR coefficients and UL source control, and optionally enables AP DMIC-specific settings. High-rate clock supplies are connected only when stored rates exceed 48 kHz.

## Dependencies
- MT8186 clock, GPIO, common, register, and interconnection definitions.
- Common MediaTek ADDA rate-transform helpers from `mtk-dai-adda-common.h`.
- ALSA SoC DAPM, control, and DAI frameworks.
- MTKAIF calibration fields in `struct mt8186_afe_private`.

## Integration Points
- Registered through the AFE platform's DAI callback list.
- Routes ADDA to memif, gain, SRC, PCM, and AP DMIC paths defined elsewhere in the MT8186 AFE.
- Uses `APLL2_W_NAME` and audsys clock supplies for high-resolution DAC/ADC clocks.
- Shares private data between ADDA and AP DMIC so route decisions see the same capture/playback rate state.

## Risks
- MTKAIF protocol and phase values must be valid before protocol 2 clock-p2 capture routes are powered; invalid calibration logs errors and skips delay programming.
- Register programming is hardware-specific and order-sensitive, especially SDM auto reset, IIR coefficients, and DMIC mode fields.
- DAPM route decisions depend on cached rates, so unusual startup ordering could leave high-resolution clock routes disabled until `hw_params` updates state.

## Test/Build Signals
- Build signal is successful linking with ADDA common helpers and MT8186 register macros.
- Runtime signals include working ADDA playback, analog/MTKAIF capture, AP DMIC capture, MTKAIF DMIC switch behavior, and high-rate 96/192 kHz ADDA streams.
- Board validation should confirm GPIO pin states toggle correctly and MTKAIF calibration-dependent paths do not log calibration failures during normal capture.
