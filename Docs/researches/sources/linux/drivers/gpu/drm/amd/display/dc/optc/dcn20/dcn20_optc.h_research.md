# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn20/dcn20_optc.h

## Purpose
This header declares the DCN2.0 OPTC register and field extensions plus the public functions implemented by `dcn20_optc.c`.

## Important APIs/Data Structures
- `TG_COMMON_REG_LIST_DCN2_0()` extends base DCN registers with global controls, GSL windows, vupdate keepout, DSC start, CRC control, ODM data format/bytes/width/memory config, DWB source select, manual flow, DRR control, and pipe update status.
- `TG_COMMON_MASK_SH_LIST_DCN2_0()` adds fields for master-update DB coordinates, global update lock, pipe update status, GSL windows, DSC start, CRC DSC/combine modes, ODM segment/data/DSC fields, memory selection, DWB source, manual flow, DRR, and VTG fields.
- Declared APIs cover initialization, CRTC enable, GSL, DSC, ODM, source readback, triple/double-buffer lock control, manual trigger, CRC configuration, and DRR readback.

## Control Flow
The header supports a DCN2 initialization path where register metadata is built from these macros and `dcn20_timing_generator_init()` installs a vtable using DCN1 base helpers plus DCN2 extensions.

## Dependencies
It includes `dcn10/dcn10_optc.h`, inheriting base OPTC structures, register variables, and DCN1 function declarations. It depends on common types such as `struct timing_generator`, `struct gsl_params`, `enum optc_dsc_mode`, `struct dc_crtc_timing`, and `struct crc_params`.

## Integration Points
DCN20 resource files include this header for timing-generator construction and function declarations. DCN201, DCN30, and DCN301 include or rely on these declarations to reuse DCN2 helper functions.

## Risks
The mask/shift list defines critical fields for ODM, DSC, and lock behavior; a field mismatch can break high-resolution combine or compressed-output modes. Some register fields are only valid on specific hardware variants, so generation-specific headers must select the right macro list.

## Test/Build Signals
Compilation validates macro compatibility. Runtime signals include correct DSC programming, ODM combine/bypass, GSL grouping, manual-trigger behavior, CRC over combined streams, and update-lock/double-buffer behavior.
