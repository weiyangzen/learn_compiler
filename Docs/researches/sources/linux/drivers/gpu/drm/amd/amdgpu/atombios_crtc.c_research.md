# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_crtc.c

## Purpose
`atombios_crtc.c` implements legacy AtomBIOS-backed CRTC programming for AMDGPU display. It converts DRM mode, connector, encoder, scaling, spread-spectrum, and PLL state into Atom command-table parameter blocks for CRTC timing, scaler/overscan, blank/enable/powergate, display engine clocks, DCE clocks, and pixel PLLs.

## Important APIs/Data Structures
Public functions include overscan/scaler setup, CRTC lock/enable/blank/powergate, `amdgpu_atombios_crtc_set_dtd_timing()`, `amdgpu_atombios_crtc_set_disp_eng_pll()`, `amdgpu_atombios_crtc_set_dce_clock()`, `amdgpu_atombios_crtc_program_pll()`, `amdgpu_atombios_crtc_prepare_pll()`, and `amdgpu_atombios_crtc_set_pll()`. Internal unions wrap multiple AtomBIOS table versions: spread-spectrum, display PLL adjustment, pixel clock, and DCE clock parameter structures.

## Control Flow
Simple CRTC operations zero a parameter block, fill CRTC ID/state fields, and execute the corresponding Atom command table. Timing setup derives DTD timing fields and sync polarity flags from `drm_display_mode`. PLL preparation determines monitor bpc, spread-spectrum eligibility, DP/LVDS/DVI/HDMI mode-specific clock information, then calls `AdjustDisplayPll` if present. PLL setting computes dividers with `amdgpu_pll_compute()`, disables spread spectrum on the target PLL, executes `SetPixelClock` using the firmware table revision-specific argument layout, computes spread-spectrum amount/step when enabled, and re-enables spread spectrum.

## Dependencies
The file depends on DRM mode types, AMDGPU display state, AtomBIOS parser helpers, AtomBIOS encoder helpers, connector helpers, ASIC spread-spectrum info, AMDGPU PLL computation, and many AtomBIOS firmware structures/macros. It relies heavily on `amdgpu_atom_parse_cmd_header()` to select version-specific command formats.

## Integration Points
Legacy DCE modesetting calls this during mode validation/commit and clock programming. Connector code provides bpc and DP clock information. Encoder helpers provide encoder mode, bridge IDs, coherent mode, and transmitter IDs. AtomBIOS command execution is the bridge to firmware/hardware programming.

## Risks
The code must handle many firmware table revisions; unknown revisions log errors and skip programming. HDMI deep-color clock scaling, DP coherent mode, external spread-spectrum handling, dual-link DVI flags, and PPLL/DCPLL selection are all sensitive to encoder/connector state. Disabling spread spectrum while another CRTC shares a PLL is guarded, but incorrect PLL ownership can still affect active displays. Several paths assume connector private data is present for digital outputs.

## Test/Build Signals
Build signals include all AtomBIOS structure versions compiling. Runtime signals include successful mode setting on LVDS/eDP/DP/DVI/HDMI legacy paths, correct adjusted pixel clocks, no "Unknown table version" errors, stable multi-CRTC PLL sharing, correct spread-spectrum enablement, and displays remaining lit through blank/enable/powergate transitions.
