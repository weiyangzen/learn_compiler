# Research: sources/linux/include/linux/soc/qcom/socinfo.h

## Purpose
Defines Qualcomm SMEM socinfo layout constants, version helpers, the shared-memory `struct socinfo`, and feature/product-code enumerations.

## Important APIs/Data Structures
Constants identify SMEM item 137 and build/chip ID lengths. `SOCINFO_MAJOR()`, `SOCINFO_MINOR()`, and `SOCINFO_VERSION()` encode/decode versions. `struct socinfo` contains format, IDs, versions, build strings, raw IDs, serial number, foundry, feature code, product code, and related metadata. Feature-code enums and macros define known ranges.

## Control Flow
The socinfo driver reads the SMEM record, interprets fields according to format, and exposes SoC identity and feature data.

## Dependencies
Depends on fixed-width types and Qualcomm SMEM-provided data layout.

## Integration Points
Qualcomm socinfo, machine identification, debugfs/sysfs reporting, and quirk selection use these definitions.

## Risks
The structure is firmware ABI with format-dependent fields. Reading newer fields on older formats can produce garbage. Fixed-size strings must remain bounded.

## Test/Build Signals
Build signals are socinfo users compiling. Runtime signals include correct SoC ID, serial/build strings, feature code, product code, and version parsing.
