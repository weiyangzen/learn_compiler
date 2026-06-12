# Research: sources/linux/arch/arm/mach-omap2/omap_opp_data.h

## Purpose
Defines the common OMAP Operating Performance Point (OPP) data contract used by SoC-specific OPP/voltage tables in mach-omap2.

## Important APIs/Data Structures
- `struct omap_opp_def` is the central tuple type: `hwmod_name`, `freq`, `u_volt`, and `default_available`.
- `OPP_INITIALIZER()` standardizes static OPP tuple creation.
- `VOLT_DATA_DEFINE()` standardizes `struct omap_volt_data` initialization for SmartReflex/voltage processor metadata.
- The header also declares exported voltage tables for OMAP3 and OMAP4 families.

## Control Flow
- Header-only contract file; no runtime flow.
- SoC-specific `.c` files use the macros to emit consistent static initializers consumed by PM/voltage code later in boot.

## Dependencies
- Includes `omap_hwmod.h` for hwmod naming conventions and `voltage.h` for voltage-domain data structures.

## Integration Points
- Consumed directly by `opp3xxx_data.c`, `opp4xxx_data.c`, and PM code that registers voltage-domain data.
- The `hwmod_name` field ties OPP data to hwmod-identified devices.

## Risks
- The warning in the file matters: using these helpers outside SoC OPP initialization would couple board or PM logic to unstable internal contracts.
- Incorrect voltage tuples or efuse metadata will not fail at compile time but can destabilize DVFS.

## Test/Build Signals
- Build signal is successful compilation of OPP data sources using these macros and declarations.
- Runtime signal is correct OPP registration, voltage scaling, and SmartReflex behavior on supported SoCs.
