# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu9_driver_if.h

## Purpose

`smu9_driver_if.h` defines the packed driver-to-SMU firmware ABI for an SMU9 PowerPlay table generation. It is a firmware contract header: the driver populates table fields in the exact layout expected by MP1/SMU firmware, then transfers those tables through SMC messages named in the matching PPSMC headers.

The file is centered on `PPTable_t`, plus auxiliary watermarks, AVFS, debug, and fuse-override table layouts. The warning at the top makes the ABI rule explicit: any structure change must increment `SMU9_DRIVER_IF_VERSION`, currently `0xE`.

## Important APIs and Data Structures

There are no functions. The important API is the binary structure layout and the numeric IDs used when transferring tables.

Key constants include DPM table sizes for GFXCLK, UVD, VCE, MP0CLK, UCLK, SOCCLK, DCEFCLK, PCIe link levels, EVV voltage levels, and PSP level mapping. Minimum and maximum level macros are derived from those counts.

Important structures:

- `PllSetting_t` stores PLL feedback multiplier, spread-spectrum multiplier, slew fraction, enable bit, and DID.
- `GbVdroopTable_t` and `QuadraticInt_t` store integer polynomial coefficients with per-coefficient shifts for voltage/guardband calculations.
- `DisplayClockTable_t` stores one display clock frequency and minimum VID.
- `PPTable_t` is the primary packed PowerPlay table. It includes power/thermal limits, I2C sensor addresses and lines, Gemini aperture data, ULV settings, SOC/GFX/UVD/VCE/MP0/UCLK/link DPM data, display clock tables, voltage modes, fan control parameters, GPIO/LED settings, AVFS equations, aging guardband parameters, boost state, ACG tables, and SMU-internal padding.
- `WatermarkRowGeneric_t` and `Watermarks_t` define four watermark ranges for SOCCLK or DCEFCLK keyed by clock and UCLK ranges.
- `AvfsTable_t` stores AVFS guardband/characterization values. Under `PPTABLE_V10_SMU_VERSION`, these are floats.
- `AvfsDebugTable_t` records PSM counts and voltages for firmware diagnostics.
- `AvfsFuseOverride_t` lets the driver override AVFS enablement, VFT curves, AVFS guardband coefficients, temperatures, inversion voltage, P2V coefficients, and enabled AVFS modules.

Table IDs `TABLE_PPTABLE` through `TABLE_PMSTATUSLOG` are used with `SMC_MSG_TransferTableDram2Smu` and `SMC_MSG_TransferTableSmu2Dram`. The file also defines UCLK fast-switch modes and DIDT bit masks/shifts for SQ, TCP, TD, and DB blocks.

## Control Flow

This header does not implement executable control flow. Its intended flow is encoded by table ownership:

1. The driver fills a `PPTable_t` from board, VBIOS, and policy data.
2. Optional tables such as `Watermarks_t`, `AvfsTable_t`, or `AvfsFuseOverride_t` are prepared in system memory.
3. The driver selects a `TABLE_*` ID and sends a table-transfer SMC message.
4. Firmware interprets the packed fields using this exact versioned layout.

The field order in `PPTable_t` also implies initialization dependencies. Voltage indexes are referenced by multiple DPM arrays, PLL settings must match corresponding DPM counts, and feature-specific fields such as ACG, CKS, Gemini, fan, and external sensors only make sense when the platform enables those capabilities.

## Dependencies

The file includes `smu9.h` and uses fixed-width integer types. It depends on the C compiler preserving `#pragma pack(push, 1)` layout for firmware-visible structures.

It is coupled to SMU firmware that understands `SMU9_DRIVER_IF_VERSION 0xE`, `PPTABLE_V10_SMU_VERSION`, the fixed DPM counts, table IDs, and unit conventions such as MHz, 10 KHz, Celsius, Watts, Amps, mOhms, SVI2 VID, and DID encodings.

The table-transfer constants depend on PPSMC message headers that define `TransferTableDram2Smu` and `TransferTableSmu2Dram`, although those message definitions are not in this file.

## Integration Points

The primary integration point is the SMU manager code for SMU9/Vega-family ASICs, which allocates or maps driver DRAM buffers, populates these structures, and asks firmware to import or export them.

PowerPlay table parsing integrates with `PPTable_t`: board thermal limits, fan targets, DPM clocks, voltages, spread-spectrum settings, and sensor wiring all land in this structure before firmware uses them.

Runtime display code integrates through `Watermarks_t`; AVFS and silicon characterization code integrate through `AvfsTable_t`, `AvfsDebugTable_t`, and `AvfsFuseOverride_t`; diagnostics or tools integrate through `TABLE_PMSTATUSLOG` and related transfer IDs.

## Risks

This file is ABI-sensitive. Reordering fields, changing field widths, changing packing, or updating a count macro without coordinating firmware can make the driver and SMU read different fields from the same bytes.

Many values use firmware-specific units and compact encodings. Confusing MHz with 10 KHz, VID with millivolts, or lane/gen encodings with literal values would produce plausible-looking but wrong tables.

`AvfsTable_t` changes representation based on `PPTABLE_V10_SMU_VERSION`. Any build configuration or include-order mistake that changes this macro would alter structure size and field interpretation.

The table contains many parallel arrays indexed by DPM level or voltage level. Callers must keep counts, voltage indexes, and table lengths consistent or firmware may select an invalid voltage, PLL setting, or display watermark.

## Test and Build Signals

Build coverage should catch missing integer types, include problems, and obvious duplicate type conflicts, but it cannot validate ABI compatibility by itself.

Useful validation signals include a successful SMU driver-interface version check, successful table transfer messages, stable DPM level enumeration, correct fan and thermal behavior, valid watermarks after display mode changes, and working AVFS/fuse override paths on hardware that supports them.

ABI-sensitive changes should be checked with structure-size and offset comparisons against firmware expectations, plus runtime smoke tests for table upload, table download, and representative DPM transitions.
