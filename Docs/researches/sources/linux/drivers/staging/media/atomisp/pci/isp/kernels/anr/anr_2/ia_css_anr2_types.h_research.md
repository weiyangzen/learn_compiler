# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_types.h

## Purpose
This public type header defines ANR2 threshold table dimensions and storage.

## Important APIs/Data Structures
`ANR_PARAM_SIZE` is `13`. `struct ia_css_anr_thres` stores `s16 data[13 * 64]`.

## Control Flow
No code executes. Host defaults and user configuration use this flat threshold table, while the encoder reshapes it into VMEM vectors.

## Dependencies
It includes `type_support.h`.

## Integration Points
`ia_css_types.h` exposes `struct ia_css_anr_thres` through `struct ia_css_isp_config`, and ANR2 encoder/table files consume it.

## Risks
The hard-coded `64` must match `ISP_VEC_NELEMS` used by the encoder on supported hardware. No range validation is expressed in the type.

## Test/Build Signals
Build validates size consistency in initializers. Runtime validation is correct ANR2 threshold application.
