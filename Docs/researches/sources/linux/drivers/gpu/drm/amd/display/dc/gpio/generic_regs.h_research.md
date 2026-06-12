# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/generic_regs.h

## Purpose
Defines generic GPIO mux register descriptors and macro initializers shared by DCN factories.

## Important APIs/Data Structures
Defines `struct generic_registers` with embedded GPIO register descriptors and a mux register. Defines `struct generic_sh_mask` with `GENERIC_EN` and `GENERIC_SEL`.

## Control Flow
No executable flow. Macros expand GPIO MASK/A/EN/Y descriptors and mux fields for generic IDs.

## Dependencies
Includes `gpio_regs.h` and expects factory files to supply `REG` and `SF_GENERIC` expansion macros.

## Integration Points
Per-generation factories build static generic descriptor arrays from this header; `hw_generic.c` uses the descriptors to write mux enable/select fields.

## Risks
The macro `GENERIC_GPIO_REG_LIST_ENTRY` uses a token `cd` in its register-field names, so factory macro context must match expected generated register naming.

## Test/Build Signals
Builds of DCN factory files validate macro expansion. Runtime `dal_mux_setup_config` validates register writes through `hw_generic.c`.
