# Research: sources/linux/arch/arm/mach-omap2/powerdomain-common.c

## Purpose
Provides small shared helpers that map memory-bank indices to the correct OMAP3/OMAP4 powerdomain register masks for ON, RETENTION, and STATUS fields.

## Important APIs/Data Structures
- `omap2_pwrdm_get_mem_bank_onstate_mask()`
- `omap2_pwrdm_get_mem_bank_retst_mask()`
- `omap2_pwrdm_get_mem_bank_stst_mask()`
- The file encodes common mask aliases for up to five memory banks.

## Control Flow
- Each helper is a simple `switch` on bank index `0..4`.
- Invalid indices trigger `WARN_ON(1)` and return `-EEXIST` cast into `u32`.

## Dependencies
- Depends on CM/PRM register-bit headers for OMAP3 and OMAP4.
- Included by architecture-specific powerdomain operation code that needs common mask lookup.

## Integration Points
- Used by low-level powerdomain implementations outside this file when programming or reading bank power-state fields.
- Complements the generic powerdomain API in `powerdomain.c` with shared register-layout knowledge.

## Risks
- Returning an error code in an unsigned type is idiomatic but easy to misuse if callers do not validate inputs.
- Any incorrect mask alias affects all consumers for that bank position.

## Test/Build Signals
- Build signal is straightforward compilation and linkage into mach-omap2 PM code.
- Runtime signal is correct memory-bank state programming and reporting in powerdomain operations.
