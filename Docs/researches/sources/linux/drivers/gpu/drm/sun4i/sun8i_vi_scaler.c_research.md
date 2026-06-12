# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_vi_scaler.c

## Purpose
This file programs the video scaler unit used by Allwinner VI layers and by DE33 UI scaling. It handles luma and chroma scaling, coefficients, phases, and hardware-generation-specific scaler base addresses.

## Important APIs/Data Structures
Public functions are `sun8i_vi_scaler_enable()` and `sun8i_vi_scaler_setup()`. Large static coefficient tables cover luma/chroma, left/right, Lanczos-like and bicubic filter variants. Internal helpers compute the scaler base, choose coefficient index, and write coefficient banks.

## Control Flow
`sun8i_vi_scaler_base()` selects DE33, DE3, or DE2 base math. `sun8i_vi_scaler_setup()` converts DRM 16.16 scale and phase to 20-bit scaler fixed point, packs input/output sizes, computes chroma phase with a special YUV420 adjustment, optionally sets DE3+ scale mode, writes luma and chroma size/step/phase registers, and calls coefficient programming. `sun8i_vi_scaler_enable()` sets enable and coefficient-ready bits or clears the control register.

## Dependencies
It depends on `sun8i_vi_scaler.h`, `sun8i_mixer.h`, `drm_format_info` subsampling fields, and regmap writes through `struct sun8i_layer`. DE33 address math depends on `DE33_CH_SIZE` from mixer configuration.

## Integration Points
`sun8i_vi_layer_update_coord()` calls this for VI scaling and chroma expansion. `sun8i_ui_layer_update_coord()` calls it on DE33 UI layers. Atomic plane validation uses scale limits from the header.

## Risks
The coefficient programming currently computes the vertical offset using `hstep` again, so any intended `vstep`-specific selection would not occur. Chroma phase handling is inherited from BSP behavior and explicitly not fully explained. Subsampling divisions assume valid nonzero `hsub`/`vsub`. Register base math differs by hardware generation and is easy to break when adding SoCs.

## Test/Build Signals
Build coverage requires DRM fourcc format info and mixer constants. Runtime validation should include RGB and YUV scaling, YUV420 chroma alignment, DE2/DE3/DE33 hardware, fractional phases, scaler disable, and formats with and without chroma subsampling.
