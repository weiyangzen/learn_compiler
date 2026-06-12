# Research: sources/linux/drivers/media/platform/samsung/s3c-camif/camif-regs.h

## Purpose
This header defines CAMIF register offsets, bit masks, field encoders, and the MMIO helper prototypes used by the capture driver. It documents the hardware register map for camera input, windowing, target format, DMA, scaler, status, capture enable, image effects, and memory input controls.

## Important APIs/Data Structures
Important macro groups are `S3C_CAMIF_REG_CISRCFMT`, `CIWDOFST_*`, `CIGCTRL_*`, DMA address macros `S3C_CAMIF_REG_CIYSA/CICBSA/CICRSA`, target format bits `CITRGFMT_*`, DMA control bits `CICTRL_*`, scaler bits `CISCCTRL_*`, status bits `CISTATUS_*`, capture bits `CIIMGCPT_*`, and image-effect bits `CIIMGEFF_*`. It also declares all `camif_hw_*` helpers and defines inline `camif_hw_get_status()`.

## Control Flow
The header has no driver lifecycle of its own. Its macros are consumed whenever the capture path initializes hardware, handles interrupts, updates crop/scaler/effects, and enables or disables capture.

## Dependencies
It includes `<linux/bitops.h>`, `camif-core.h`, and the S3C CAMIF platform interface. It assumes callers hold the appropriate CAMIF locks before using the declared helpers or inline status read in interrupt-sensitive paths.

## Integration Points
`camif-regs.c` implements the declared helpers. `camif-capture.c` uses selected status and helper APIs while core/variant data in `camif-core.c` determines which register offsets and fields are valid.

## Risks
Macros encode variant-specific comments and overlapping behavior; using an S3C6410-only bit on S3C244x or vice versa can corrupt register state. The inline status accessor exposes direct MMIO reads, so callers must handle ordering and locking.

## Test/Build Signals
The header is validated by compiling CAMIF register and capture code. Runtime signal is indirect: successful source format setup, scaler operation, IRQ status interpretation, and capture enable/disable all depend on these constants matching hardware.
