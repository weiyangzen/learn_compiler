# Research: sources/linux/drivers/gpu/drm/i915/display/intel_audio_regs.h

## Purpose

`intel_audio_regs.h` defines the MMIO register addresses and bit fields used by i915 display audio programming. It covers legacy G4X, IBX/CPT/VLV pipe audio registers, HSW+ transcoder audio registers, DP 2.0 audio SDP split control, CDCLK timestamp registers, audio workarounds, and VLV LPE audio debug controls.

## Important APIs and Data Structures

- G4X definitions include `G4X_AUD_CNTL_ST`, `G4X_HDMIW_HDMIEDID`, `G4X_ELD_VALID`, ELD address, ACK, and buffer-size masks.
- IBX/CPT/VLV definitions provide pipe-indexed `*_HDMIW_HDMIEDID`, `*_AUD_CNTL_ST`, `*_AUD_CFG`, and shared `*_AUD_CNTL_ST2` registers.
- `AUD_CONFIG_*` fields describe N programming, pixel clock selection, N/CTS disable behavior, and the HDMI pixel-clock encodings consumed by `intel_audio.c`.
- HSW+ definitions include `HSW_AUD_CFG()`, `HSW_AUD_MISC_CTRL()`, `HSW_AUD_M_CTS_ENABLE()`, `HSW_AUD_DIP_ELD_CTRL()`, `AUD_DIG_CNVT()`, `HSW_AUD_EDID_DATA()`, and `HSW_AUD_PIN_ELD_CP_VLD`.
- `AUD_DP_2DOT0_CTRL()` and `AUD_ENABLE_SDP_SPLIT` control DP 2.0 audio split behavior.
- `AUD_FREQ_CNTRL`, `AUD_PIN_BUF_CTL`, `AUD_TS_CDCLK_M`, `AUD_TS_CDCLK_N`, and `AUD_CONFIG_BE` support power, buffer, timestamp, and hblank/sample workaround programming.

## Control Flow

The header has no runtime control flow. Its definitions are consumed by platform hook code that selects G4X, IBX/CPT/VLV, or HSW+ register families and then reads, writes, or read-modify-writes exact bits during audio enable, disable, power, sample-rate sync, and CDCLK updates.

## Dependencies

It includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, `_MMIO_TRANS`, `_MMIO_BASE_PORT3`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`. It depends on platform constants such as `VLV_DISPLAY_BASE`, `PORT_B`, and transcoder/pipe index conventions supplied by the display register infrastructure.

## Integration Points

`intel_audio.c` is the primary consumer. The definitions also establish the bit-level contract with display power management and workaround code that touches audio registers. Any register rename, address change, or field mask adjustment directly affects audio hardware programming.

## Risks

Incorrect masks or register address macros can corrupt unrelated display state because many registers share packed fields for different pipes/transcoders. The `AUD_CONFIG_N()` macro splits N across upper and lower fields, so changes must preserve that layout. Platform-specific address families are similar but not interchangeable; using CPT registers on IBX or VLV, for example, would silently target the wrong MMIO range. Several constants use raw shifts rather than `REG_BIT`, so field width and pipe indexing assumptions need extra care.

## Test and Build Signals

Build signals include successful preprocessing of all register macros through `intel_audio.c`. Runtime signals include correct ELD valid bit transitions, working HDMI/DP audio across legacy and HSW+ platforms, correct sample-rate N programming, no MMIO warnings, and stable audio after CDCLK changes or DP 2.0 SDP split toggles.
