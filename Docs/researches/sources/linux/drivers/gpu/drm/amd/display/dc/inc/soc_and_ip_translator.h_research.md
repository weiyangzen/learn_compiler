# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/soc_and_ip_translator.h

## Purpose
`soc_and_ip_translator.h` declares a small translator object that converts DC/ASIC information into DML2 SoC bounding-box and IP capability data.

## Important APIs/Data Structures
`soc_and_ip_translator_funcs` contains `get_soc_bb`, which fills `dml2_soc_bb` from `dc` and DML2 configuration options, and `get_ip_caps`, which fills `dml2_ip_capabilities`. `soc_and_ip_translator` stores the function table. Factory functions are `dc_create_soc_and_ip_translator` and `dc_destroy_soc_and_ip_translator`.

## Control Flow
Callers create a translator for a `dce_version`, then invoke the function table to populate DML2 inputs. Destruction takes a double pointer, matching common DC ownership patterns.

## Dependencies
It includes `dc.h` and `dml_top_soc_parameter_types.h`, tying the interface to Display Core and DML2 top-level SoC/IP parameter structures.

## Integration Points
DML2 configuration and validation code use this abstraction to obtain per-ASIC SoC and IP limits without hard-coding them in generic resource code.

## Risks
The factory must choose a translator matching the DC version. Incorrect capabilities or bounding boxes can cause invalid bandwidth validation or overly conservative mode rejection.

## Test/Build Signals
Build signals are DML2 type compatibility and factory implementation availability. Runtime signals include DML2 validation decisions matching expected ASIC capabilities and no null translator function calls.
