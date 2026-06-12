# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dc_features.h

## Purpose

This header defines a static feature/capability macro set for the DC display block. It is a compile-time description of block presence, instance counts, maximum supported counts, memory power-gating support, PHY/link capabilities, sync-cell settings, and display datapath constants used by the Display Mode Library and related DC code.

The file has no executable code. Its role is to centralize generated or hardware-derived feature constants that other source files can include when sizing arrays, selecting feature paths, or encoding ASIC capability assumptions.

## Important APIs/Data Structures

There are no functions, structs, or enums declared in this file. The important interface is the macro namespace:

- Presence and count macros: `DC__PRESENT`, `DC__NUM_DPP`, `DC__NUM_OPP`, `DC__NUM_OTG`, `DC__NUM_DWB`, `DC__NUM_DIG`, `DC__NUM_AUX`, `DC__NUM_PIPES`, and matching `__MAX` and per-instance `__N_PRESENT` forms.
- Voltage-state sizing: `DC__VOLTAGE_STATES` defines the maximum ASIC voltage-state count supported by the generated model path.
- Link and display feature macros: HDMI/DP/MST support, low-power DIG support, resync FIFO sizes, HPD/DDC/PHY counts, TMDS link mode, pixel PLL count, and PHYPLL pixel clock usage.
- Block and memory-power-gating macros: top-level block presence for DCCG, DCHUBBUB, DCHUBP, HDA, DIO, DCIO, DMU, DPP, MPC, OPP, OPTC, MMHUBBUB, WB, plus per-block `*_MEM_PG` values.
- Datapath constants: pixel-credit constants between DCHUBP/DPP/MPC/OPP/OPTC, `DC__SFR_SFT_ROUND_TRIP_DELAY`, `DC__REPEATER_PROJECT_MAX`, and `DC__SURFACE_422_CAPABLE`.

## Control Flow

There is no runtime control flow. The header is a guarded sequence of `#define` statements. Inclusion controls compile-time conditional code, array limits, and constant propagation in downstream code.

The only documented macro is `DC__VOLTAGE_STATES`, whose comment clarifies that it is the maximum supported voltage-state count rather than the exact state count for every ASIC.

## Dependencies

This file has no includes and no direct dependencies beyond the C preprocessor. Its consumers must interpret symbolic macro values such as `vid_sync_gf14lpp`, `tmds_link_dual`, and `dedicated` in contexts where those tokens are meaningful or used as generated constants.

## Integration Points

The macro set integrates with DML and DC code that needs static capacity information. The values describe a four-pipe/four-DPP/four-OPP/four-OTG class configuration with two display writeback blocks, four DIG/AUX/HPD/DDC instances, four PHYs, HDMI/DP/MST support, no DSC in this specific feature set, and selected memory power gating for blocks such as WBIF, AZ, WBSCL memories, and DMCU memory.

The presence/max macro pairs are useful for generated code that may test both exact values and per-instance availability. The `DC__TOP_BLKS__*` macros provide a top-block inventory, and the `DC__*_MEM_PG` aliases provide both DC-prefixed and block-local macro names for memory power-gating paths.

## Risks

Because this header is pure compile-time configuration, stale values can create broad mismatches between the compiled driver model and actual hardware capability. A wrong count can under-size or over-enable arrays and loops in consumers. A wrong presence macro can compile in paths for blocks that are not available, or hide blocks that are present.

The macro namespace is large and repetitive. Manual edits are error-prone because many capabilities have families of related macros: value, value-specific marker, max value, max marker, and per-instance presence markers. Updating only one member of a family can leave contradictory compile-time facts.

The file does not express dependencies between macros. For example, display writeback presence, DWB count, WBIF memory power gating, and WBSCL memory power gating are related concepts but can be edited independently.

## Test/Build Signals

The primary build signal is successful preprocessing and compilation of all DML/DC consumers. Since the file has no executable code, regressions usually appear as compile-time array bounds issues, missing token definitions in generated code, or runtime capability mismatches in display initialization.

Useful validation signals include checking that detected resource-pool counts agree with the compiled macros, that no consumer assumes more than `DC__VOLTAGE_STATES`, and that feature-dependent display paths such as HDMI, DP MST, writeback, memory power gating, and PHY enumeration behave consistently with these constants.
