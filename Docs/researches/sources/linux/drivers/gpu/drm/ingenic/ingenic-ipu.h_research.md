# Research: sources/linux/drivers/gpu/drm/ingenic/ingenic-ipu.h

## Purpose
This header defines the Ingenic JZ47xx IPU register map and bitfields used by the DRM IPU plane driver. It is a hardware contract file: it exposes offsets for control, status, format, DMA address, geometry, stride, resize coefficient, CSC, and physical test-address registers.

## Important APIs/Data Structures
There are no C functions or structures. Important definitions include `JZ_REG_IPU_*` offsets, `JZ_IPU_CTRL_*` control bits, `JZ_IPU_STATUS_OUT_END`, input/output geometry shifts, stride shifts, `JZ_IPU_D_FMT_*` input/output format encodings, `JZ4725B_IPU_RSZ_*` LUT fields, `JZ4760_IPU_RSZ_*` coefficient fields, and CSC offset shifts.

## Control Flow
The header has no runtime control flow. Runtime users build register values from these macros before calling regmap helpers in the C driver.

## Dependencies
It depends on Linux `BIT()` definitions being available through including C files. It is included by `ingenic-ipu.c`.

## Integration Points
`ingenic-ipu.c` uses this header to program the IPU plane during atomic update, IRQ handling, format selection, scaling coefficient upload, CSC setup, and bind-time regmap bounds.

## Risks
Incorrect bit shifts or register offsets directly corrupt IPU programming. Some format encodings share numeric values depending on RGB/YUV interpretation, so users must combine the right input format family with the right source format. The resize LUT encodings differ between JZ4725B and JZ4760, making accidental cross-SoC use risky.

## Test/Build Signals
Build coverage comes from compiling the Ingenic DRM IPU driver. Functional signals are successful plane modesets, format conversion, scaling, and vblank-driven address updates on JZ4725B/JZ4760 hardware.
