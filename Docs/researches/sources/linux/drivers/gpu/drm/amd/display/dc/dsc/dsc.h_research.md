# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dsc.h

## Purpose
This header is the public DSC hardware-abstraction contract inside AMD Display Core. It defines how higher-level code describes a DSC stream and how hardware backends expose DSC operations.

## Important APIs/Data Structures
Important structures are `dsc_config`, `dsc_optc_config`, `dcn_dsc_state`, `dcn_dsc_reg_state`, `union dsc_enc_slice_caps`, `dsc_enc_caps`, and `dsc_funcs`. The `dsc_funcs` table includes capability, readback, validation, programming, PPS packing, enable/disable, disconnect, wait, single-engine caps, and FGCg hooks.

## Control Flow
This file has no executable control flow. It defines the data passed from DSC policy/configuration code to hardware backends and from hardware backends to OPTC or diagnostics.

## Dependencies
It includes `dc_dsc.h`, `dc_hw_types.h`, and `dc_types.h` and explicitly warns against extra includes because EDID utility builds depend on this header staying lightweight.

## Integration Points
`dc_dsc.c` uses `dsc_enc_caps` and the function table to query and configure hardware. `dcn20`, `dcn35`, and `dcn401` provide concrete implementations. OPTC programming consumes `dsc_optc_config`.

## Risks
This header is a cross-module ABI. Adding dependencies can break utility builds, while changing struct layout or callback semantics impacts every DSC backend and resource constructor.

## Test/Build Signals
Build signals include EDID utility compatibility and all DSC backend compilation. Runtime signals include backends correctly filling `dcn_dsc_state` and accepting the same `dsc_config` produced by policy code.
