# Research: sources/linux/sound/soc/codecs/wm_hubs.c

## Purpose

`wm_hubs.c` provides shared analogue audio support for Wolfson WM899x hub-family codecs. It defines common controls, DAPM widgets/routes, headphone DC servo handling, Class W update logic, microphone-bias delays, lineout topology handling, and exported helpers used by concrete codec drivers.

## Important APIs/Data Structures

- `wm_hubs_spkmix_tlv` is an exported TLV scale for speaker mixer controls.
- `struct wm_hubs_dcs_cache` stores cached DC-servo offset settings keyed by left/right headphone volume.
- `analogue_snd_controls` defines shared input, mixer, output, earpiece, speaker, headphone, and lineout controls.
- `analogue_dapm_widgets` and route arrays define shared analogue DAPM topology, with separate differential and single-ended route sets for LINEOUT1 and LINEOUT2.
- Exported helpers include `wm_hubs_add_analogue_controls()`, `wm_hubs_add_analogue_routes()`, `wm_hubs_handle_analogue_pdata()`, `wm_hubs_vmid_ena()`, `wm_hubs_set_bias_level()`, `wm_hubs_update_class_w()`, and `wm_hubs_dcs_done()`.
- Exported controls `wm_hubs_hpl_mux` and `wm_hubs_hpr_mux` select mixer versus DAC headphone input and update Class W state.

## Control Flow

- `wm_hubs_add_analogue_controls()` latches volume-update bits, enables default zero-cross settings, adds shared ALSA controls, and registers common DAPM widgets.
- `wm_hubs_add_analogue_routes()` initializes DCS cache/completion state, registers common routes, then adds differential or single-ended lineout route variants based on caller arguments.
- Headphone DAPM power-up enables charge pump and headphone stages, configures DC servo timing, runs `enable_dc_servo()`, then removes output shorts. Power-down clears output/short bits, disables delays, clears the servo trigger register, and powers down HPOUT1.
- DC servo startup either reuses a cached offset for a direct DAC-to-headphone path or triggers startup/series calibration, reads back offsets, applies optional platform correction codes, writes corrected values, and caches the result when appropriate.
- Headphone volume writes go through `wm8993_put_dc_servo()` so active headphone paths can request single DC-servo updates after gain changes.
- Class W updates check for direct DAC headphone routing and an optional codec-specific digital-path predicate before toggling dynamic charge-pump voltage/frequency bits.
- Platform-data handling sets lineout mode, feedback bits, mic-bias delays, and optional jack-detect threshold fields.

## Dependencies

- WM8993/WM8994 register definitions and bit fields from local codec/MFD headers.
- ALSA SoC component, DAPM, control, TLV, and route APIs.
- Kernel completion and IRQ APIs for DC-servo done notification.
- Device-managed allocation for DC-servo cache entries.

## Integration Points

- Concrete codec drivers must place `struct wm_hubs_data` first in their private data as required by the header.
- Codec probe paths call the exported control/route helpers to install the shared analogue surface.
- Codec interrupt handlers can wire DC-servo completion IRQs to `wm_hubs_dcs_done()`.
- Board/platform data is applied through `wm_hubs_handle_analogue_pdata()`.
- Codec bias-level transitions can call `wm_hubs_vmid_ena()` and `wm_hubs_set_bias_level()` to coordinate lineout and input clamp behavior.

## Risks

- DC-servo calibration is timing-sensitive and register-family-dependent; wrong `dcs_readback_mode`, missing IRQ completion, or bad timeout behavior can leave headphone offsets incorrect.
- Cache entries are never removed during normal operation; this is acceptable for a small volume-keyed cache but should not grow unexpectedly through invalid volume states.
- Class W enablement depends on accurate route inspection; analogue paths mixed into headphone output must disable dynamic charge-pump behavior.
- Lineout event state is stored in booleans and reconciled during bias-on; missing DAPM events can leave single-ended lineout enables wrong.
- Platform-data threshold writes are skipped unless `micd_scthr` is set in `wm_hubs_data`.

## Test/Build Signals

- Build signal is successful compilation of concrete WM899x codec drivers that include `wm_hubs.h` and link these exported symbols.
- Runtime signals include registered shared controls, DAPM route creation, headphone power-up without DC-servo timeout logs, and correct Class W debug state when headphone routes change.
- Hardware validation should cover headphone volume changes while active, suspend/resume bias transitions, single-ended and differential lineout configurations, mic-bias delays, earpiece enable/disable, and speaker boost paths.
