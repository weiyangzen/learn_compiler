# Research: sources/linux/drivers/staging/media/ipu3/ipu3-tables.h

## Purpose
This header publishes the static CSS tuning tables and default ISP parameter blocks used by the IPU3 ImgU CSS layer. It does not define table contents; it gives other IPU3 CSS code a common declaration point for Bayer downscaler, scaler, GDC, XNR3, and IPU3 UAPI defaults.

## Important APIs/Data Structures
- `struct imgu_css_bds_config` groups horizontal/vertical BDS phase arrays, pattern arrays, pattern length, and enable flags for Bayer-domain scaling.
- `struct imgu_css_xnr3_vmem_defaults` stores four 16-entry signed LUT vectors for XNR3 VMEM defaults.
- Length and fixed-point macros (`IMGU_BDS_CONFIG_LEN`, `IMGU_SCALER_DOWNSCALE_4TAPS_LEN`, `IMGU_SCALER_FP`, `IMGU_GDC_LUT_LEN`) define compile-time array shapes for tables implemented elsewhere.
- Extern declarations expose default blocks such as `imgu_css_bnr_defaults`, `imgu_css_gamma_lut`, `imgu_css_ae_grid_defaults`, and `imgu_css_awb_defaults`.

## Control Flow
This file has no runtime control flow. It is consumed at compile time by CSS initialization/configuration code that selects a table entry or copies defaults into firmware parameter buffers.

## Dependencies
- Includes `<linux/bitops.h>` for `BIT()`.
- Includes `ipu3-abi.h`, which defines the firmware/UAPI structures embedded in the table declarations.

## Integration Points
The declarations are intended for IPU3 CSS code that builds firmware parameter payloads. The table dimensions must match the definitions in the corresponding table source file and the ABI fields expected by IPU3 firmware.

## Risks
The arrays are firmware ABI-sensitive: changing dimensions, element types, or default block types will break consumers or corrupt CSS parameter payloads. Because the file only declares externs, missing or mismatched definitions surface as link errors or harder-to-debug firmware misconfiguration.

## Test/Build Signals
Build signals are compiler and linker validation of array declarations against their definitions. Runtime validation is indirect: successful IPU3 pipeline configuration and image quality depend on firmware accepting these defaults.
