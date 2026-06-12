# Research: sources/linux/drivers/media/platform/ti/am437x/am437x-vpfe_regs.h

## Purpose
This header defines AM437x VPFE/CCDC register offsets and bit masks used to program capture, DMA, interrupt, raw Bayer processing, YCbCr sync modes, and module configuration.

## Important APIs/Data Structures
The file is a register constant map. Major offsets include `VPFE_PCR`, `VPFE_SYNMODE`, `VPFE_HORZ_INFO`, `VPFE_VERT_START`, `VPFE_VERT_LINES`, `VPFE_SDR_ADDR`, `VPFE_CLAMP`, `VPFE_DCSUB`, `VPFE_BLKCMP`, `VPFE_VDINT`, `VPFE_ALAW`, `VPFE_REC656IF`, `VPFE_CCDCFG`, `VPFE_DMA_CNTL`, `VPFE_CONFIG`, and interrupt status/enable/clear registers.

Bit definitions cover sync polarity, frame format, data size, pixel format, write enable, VD/HD enable, LPF/A-law/black clamp fields, line alignment, SDR offsets, BT.656 mode, data packing, interrupt bits, DMA overflow, and top-level config enable/standby fields.

## Control Flow
There is no executable control flow. The driver writes these constants through `vpfe_reg_write()` during CCDC restore, raw/YcbCr configuration, window setup, DMA address programming, interrupt clear/attach/detach, PM context save/restore, and top-level module enable.

## Dependencies
The header assumes Linux `BIT()` is available through included headers in the C/header inclusion chain. It is consumed by `am437x-vpfe.h` and `am437x-vpfe.c`.

## Integration Points
This is the hardware register contract for the AM437x VPFE driver. It connects V4L2 format/crop/buffer decisions to concrete CCDC and DMA register programming.

## Risks
Incorrect offsets or masks can corrupt hardware programming, especially for packed fields in `VPFE_SYNMODE`, `VPFE_CLAMP`, and interrupt registers. Alignment constants such as `VPFE_32BYTE_ALIGN_VAL` and `VPFE_HSIZE_OFF_MASK` must remain consistent with DMA constraints. Context-save code indexes registers by offset shifted by two, so `VPFE_REG_END` must remain beyond every saved offset.

## Test/Build Signals
Compile tests validate macro availability. Runtime tests should confirm raw Bayer setup, YCbCr BT.656 setup, crop/window programming, SDR address alignment, interrupt delivery/clearing, and PM context restore.
