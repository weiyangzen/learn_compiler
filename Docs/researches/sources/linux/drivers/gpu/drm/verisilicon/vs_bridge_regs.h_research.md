# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_bridge_regs.h

## Purpose
Defines Verisilicon DC register offsets and bitfields for output bridge/panel control, DPI format selection, DP format selection, panel start, and bridge commit.

## Important APIs/Data Structures
Macros include `VSDC_DISP_PANEL_CONFIG(n)`, polarity/enable/running/YUV bits, `VSDC_DISP_DPI_CONFIG(n)` format encodings, `VSDC_DISP_DP_CONFIG(n)` RGB/YUV encodings, `VSDC_DISP_PANEL_START`, and `VSDC_DISP_PANEL_CONFIG_EX_COMMIT`.

## Control Flow
No executable flow. The macros are consumed by bridge atomic enable/disable paths to compose register writes through regmap.

## Dependencies
Uses Linux `BIT()` and `GENMASK()` macros. The register layout is documented as based on Verisilicon hardware definitions.

## Integration Points
Integrated primarily with `vs_bridge.c`. Output index macros depend on the CRTC/output id convention shared by `vs_crtc` and `vs_drm`.

## Risks
Incorrect bit shifts or masks can silently misprogram display output. The DP and DPI format enum values are hardware ABI and must stay aligned with the DC specification.

## Test/Build Signals
Compile validates macro syntax only. Runtime signals are correct DPI/DP output format, polarity, YUV flag behavior, and successful commit-triggered display updates.
