# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_param.h

## Purpose
This header defines the ISP DMEM parameter layout for AA2.

## Important APIs/Data Structures
`struct sh_css_isp_aa_params` contains a single signed 32-bit `strength` field.

## Control Flow
No code executes. Generated parameter processing casts a DMEM offset to this struct and writes the strength from `ia_css_aa_config`.

## Dependencies
It includes `type_support.h` for fixed-width signed types.

## Integration Points
`ia_css_isp_params.c` uses this layout when an AA memory block is present in the selected binary.

## Risks
The struct must match firmware layout exactly. Even this single field depends on scale and signedness expected by the ISP kernel.

## Test/Build Signals
Build validates type availability. Runtime signal is AA strength taking effect without corrupting adjacent DMEM parameters.
