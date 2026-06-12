# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-scaler.c

## Purpose
`dcss-scaler.c` programs the three DCSS scaler channels. It computes fixed-point filter coefficients, source/destination format and resolution registers, chroma phase increments, bit depth, RGB10 ordering, and deferred scaler enable writes.

## Important APIs/Data Structures
`struct dcss_scaler` owns three `struct dcss_scaler_ch` channel objects, each with MMIO base, context-loader offsets, cached scaler/data-control state, chroma start phases, and nearest-neighbor selection. Public functions are `dcss_scaler_init()`, `dcss_scaler_exit()`, `dcss_scaler_ch_enable()`, `dcss_scaler_get_min_max_ratios()`, `dcss_scaler_set_filter()`, `dcss_scaler_setup()`, and `dcss_scaler_write_sclctrl()`. Internal enums represent scaler buffer formats and chroma locations.

## Control Flow
Initialization allocates the scaler object, maps three channel register blocks separated by `0x400`, and binds writes to context `CTX_SB_HP`. `dcss_scaler_setup()` classifies DRM formats as RGB, YUV422, or YUV420, selects 5-tap/7-tap coefficient programming, computes luminance/chrominance phase increments, designs Gaussian or nearest-neighbor coefficients, writes coefficient tables, configures RTRAM, bit depth, RGB10 order, source/destination formats, and per-plane resolutions. `dcss_scaler_ch_enable()` only caches enable state and marks the control register dirty; `dcss_scaler_write_sclctrl()` later writes dirty control registers from interrupt context with irqsafe context-loader APIs.

## Dependencies
The file relies on `dcss-dev.h` for context-loader writes, MMIO helpers, and `struct dcss_dev`. It uses DRM format metadata and DRM scaling-filter enums. Fixed-point math depends on kernel 64-bit division helpers and carefully chosen precision constants.

## Integration Points
`dcss-plane.c` calls `dcss_scaler_get_min_max_ratios()` during atomic check, `dcss_scaler_set_filter()` and `dcss_scaler_setup()` during plane update, and `dcss_scaler_ch_enable()` for channel visibility. CRTC or context-loader interrupt code calls `dcss_scaler_write_sclctrl()` so enable bits are committed at the right context-load phase.

## Risks
The coefficient generator uses custom fixed-point approximations; small arithmetic changes can alter image quality or overflow behavior. Chroma location is currently hard-coded to `PSC_LOC_HORZ_0_VERT_1_OVER_4` by setup. YUV 4:4:4 to 4:2:2 handling decrements source height, so minimum sizes and register underflow must be preserved. Channel ratio factors are a fixed three-entry table and are indexed without bounds checks.

## Test/Build Signals
Build signals include successful linkage against DCSS context-loader APIs and DRM scaling-filter definitions. Runtime validation should cover RGB and YUV formats, NV12/NV21 RTRAM 8-line behavior, packed YUV 5-tap paths, nearest-neighbor vs default filtering, 10-bit RGB ordering, scaling ratio limits, and interrupt-context writes from `dcss_scaler_write_sclctrl()`.
