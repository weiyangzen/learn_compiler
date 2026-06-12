# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_hevc.h

## Purpose
This header exposes the VDEC_HEVC operation table to the rest of the Meson VDEC driver.

## Important APIs/Data Structures
- Includes `vdec.h` for `struct amvdec_ops`.
- Declares `extern struct amvdec_ops vdec_hevc_ops`.

## Control Flow
There is no runtime control flow. Inclusion allows platform tables and common decode code to reference the HEVC-block ops implemented in `vdec_hevc.c`.

## Dependencies
The header depends on the Meson VDEC core type definitions in `vdec.h`. Include guards prevent duplicate declarations.

## Integration Points
`vdec_platform.c` includes this header and stores `&vdec_hevc_ops` in VP9 `amvdec_format` entries for SoCs that decode VP9 through the HEVC hardware block.

## Risks
The declaration is non-const even though the ops table is static configuration; changing constness would require matching the implementation and all consumers. Any rename or signature change breaks platform format initialization.

## Test/Build Signals
A successful compile verifies that `struct amvdec_ops` is visible and that exactly one implementation of `vdec_hevc_ops` links into the Meson VDEC module.
