# Research: sources/linux/drivers/cpufreq/longhaul.h

## Purpose
`longhaul.h` is the VIA-specific companion header for `longhaul.c`. It does not register code by itself; instead it provides the MSR layouts, multiplier decode tables, and voltage mapping tables required to interpret and program Longhaul/Powersaver hardware.

## Important APIs/data structures
- `union msr_bcr2` models the old BCR2 register used by Longhaul v1.
- `union msr_longhaul` models the later 64-bit Longhaul/Powersaver MSR, including soft bus ratio, soft VID, revision, and min/max range fields.
- Multiplier tables such as `samuel1_mults`, `samuel2_eblcr`, `ezrat_mults`, and `nehemiah_eblcr` translate between encoded hardware values and human-usable multiplier steps.
- `struct mV_pos`, `vrm85_mV`, `mobilevrm_mV`, `mV_vrm85`, and `mV_mobilevrm` provide VID-to-millivolt lookup data for voltage scaling.

## Control flow
- There is no executable control flow in this header.
- Its data tables drive the runtime branching in `longhaul_cpu_init()`, `longhaul_get_cpu_mult()`, `longhaul_get_ranges()`, and `longhaul_setup_voltagescaling()` from `longhaul.c`.

## Dependencies
- Consumed entirely by `longhaul.c`.
- Assumes compiler support for bitfields and packed interpretation of MSR layouts consistent with x86 register definitions.

## Integration points
- Acts as the hardware description layer for the VIA cpufreq driver.
- Encodes the per-core-generation knowledge that lets `longhaul.c` avoid hardcoding magic numbers inline.

## Risks
- Incorrect table contents or bitfield interpretation would silently corrupt multiplier or voltage selection.
- Several table entries are intentionally `-1` or reserved; callers must filter those correctly.
- The header mixes decode tables for multiple CPU generations, so using the wrong table for a stepping is a severe functional error.

## Test/build signals
- No standalone build or runtime hooks exist here; confidence comes from successful compilation and correct use by `longhaul.c`.
- The presence of explicit reserved entries and separate decode/writeback tables is a signal that the runtime code must validate indices carefully.
