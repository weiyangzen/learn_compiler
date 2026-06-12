# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.c

## Purpose
Implements the DCE audio hardware object behind `struct audio`. It programs Azalia endpoint registers, advertises sink audio capabilities to the audio driver, configures HDMI/DP audio DTO clocks, enables/disables endpoint hotplug audio state, and applies bandwidth-based pruning of advertised sample rates.

## Important APIs/data structures
- `dce_audio_create()` allocates `struct dce_audio`, fills `audio.base`, and installs `audio_funcs`.
- `dce_aud_az_configure()` is the main capability programming entry point for speaker allocation, descriptors, HBR capability, sink IDs, port IDs, and display name bytes.
- `dce_aud_wall_dto_setup()` programs DTO0 for HDMI TMDS and DTO1 for DP/eDP.
- `dce_aud_hw_init()`, `dce_aud_az_enable()`, `dce_aud_az_disable()`, and `dce_aud_az_disable_hbr_audio()` control endpoint global state.
- Internal helpers use `struct audio_info`, `struct audio_crtc_info`, `struct audio_dp_link_info`, `struct audio_pll_info`, `union audio_sample_rates`, and `struct dp_audio_layout_config`.

## Control flow
Register access is indirect for Azalia endpoint registers: helpers first write endpoint index and then read/write endpoint data. Configuration begins by disabling endpoint clock gating, programming speaker/allocation and connection type, iterating audio format descriptors, and filtering LPCM sample rates by HDMI or DP bandwidth. HDMI checks timing blanking and color depth; DP computes required audio SDP symbols versus available hblank symbols for MST and 128b/132b cases. HBR is advertised only if 192 kHz 8-channel audio still fits. DTO setup then derives module/phase values from HDMI pixel clock or DP audio DTO source clock and writes DCCG DTO registers.

## Dependencies
Depends on `dce_audio.h`, `audio.h`, DCE 11 register definitions, `reg_helper.h`, fixed-point math helpers, and DC signal/color/timing types. It calls logging/debug macros and uses kernel allocation/free through `kzalloc_obj()` and `kfree()`.

## Integration points
The resource pool creates this object and higher display code calls the `audio_funcs` table. It integrates with link programming through `audio_crtc_info`, with BIOS/PLL-derived clock state through `audio_pll_info`, and with the audio driver by exposing Azalia pin capabilities.

## Risks
Bandwidth pruning is sensitive to timing units, hblank calculations, MST/SST distinctions, DSC overhead, and DP encoding. Wrong DTO source ordering can break boot audio. Display name writes assume at least the hardware-sized character array. Register writes around clock gating and indirect Azalia access are sequence-sensitive.

## Test/build signals
Build coverage comes from compiling AMD DC DCE audio objects in the DRM tree. Runtime signals are HDMI/DP audio enumeration, HBR capability exposure, lipsync fields, no audio underruns at constrained timings, and correct audio after hotplug/resume. No file-local self-tests are present.
