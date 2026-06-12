# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_reg.h

## Purpose
Provides the register offsets, bit masks, and field encoders for the Allwinner A31/sun6i ISP hardware block. It centralizes the hardware programming vocabulary for frontend source selection, module enables, input/output formats, statistics, SRAM, Bayer, BDNF, AE, OB, WB, and scaler/output paths.

## Important APIs/Data Structures
`SUN6I_ISP_ADDR_VALUE()` converts byte addresses to register-address units. The file defines offset constants such as `SUN6I_ISP_FE_CFG_REG`, `SUN6I_ISP_MODULE_EN_REG`, and `SUN6I_ISP_MCH_CFG_REG`, plus field helpers like `SUN6I_ISP_MODE_INPUT_FMT(v)`, `SUN6I_ISP_AE_SIZE_WIDTH(v)`, and `SUN6I_ISP_MCH_CFG_OUTPUT_FMT(v)`. Enumerated constants encode input Bayer/YUV layouts and output YUV layouts.

## Control Flow
There is no control flow; callers combine register offsets with the field macros before MMIO writes. Typical programming order inferred from the groups is frontend configuration, interrupt setup/clear, table/stat buffer addresses, module enable bits, mode/input geometry, processing block coefficients, and output channel geometry/format.

## Dependencies
Depends only on Linux bit helpers from `<linux/kernel.h>`, especially `BIT()` and `GENMASK()`. All register access is performed by implementation files that include this header.

## Integration Points
Used by the sun6i ISP implementation to translate negotiated V4L2 formats and UAPI parameter blocks into hardware state. It integrates with the UAPI parameter configuration by exposing Bayer gain/offset and BDNF coefficient fields that correspond to user-supplied ISP parameters.

## Risks
Field macros mask values but do not validate range before truncation. Register definitions are hardware-specific; using them on a different ISP generation can silently program wrong bits. Several modules share global enable and mode registers, so read-modify-write discipline is important in callers.

## Test/Build Signals
Build coverage is mostly compile-time macro use. Runtime/debug signals include correct interrupt status clearing, expected frame completion interrupts, and visible image changes when Bayer/BDNF/WB/scaler fields are programmed.
