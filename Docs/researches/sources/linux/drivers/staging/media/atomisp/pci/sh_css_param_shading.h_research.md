# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_param_shading.h

## Purpose
`sh_css_param_shading.h` declares private helpers for generating and preparing shading correction tables.

## Important APIs/Data Structures
The declared APIs are `sh_css_params_shading_id_table_generate()` and `prepare_shading_table()`. Both operate on `struct ia_css_shading_table`, and `prepare_shading_table()` also consumes `struct ia_css_binary` plus sensor-binning and BDS factor inputs.

## Control Flow
There is no implementation control flow. The declared lifecycle is to produce either an identity table or a binary-specific transformed shading table for later parameter serialization.

## Dependencies
The header includes `<ia_css_types.h>` and `<ia_css_binary.h>` for shading table and binary definitions.

## Integration Points
`sh_css_params.c` includes this header to build SC parameter data. The implementation in `sh_css_param_shading.c` also exposes allocation/free functions through other included shading APIs, although only two helpers are declared here.

## Risks
The header does not document ownership of `target_table`; callers must know the implementation allocates a new table that must be freed. Correctness depends on the binary dimensions and BDS factor matching the selected ISP stage.

## Test/Build Signals
Build signals are successful compilation against CSS type and binary definitions. Runtime signals come from shading table generation and storage in the parameter update path.
