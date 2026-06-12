# Research: sources/linux/sound/soc/sdca/sdca_regmap.c

## Purpose
This file maps parsed SDCA controls into regmap access policy, cache defaults, and initialization/default writes. It lets SDCA controls behave like registers while respecting DisCo access modes, channel-number lists, volatility, deferrability, and constants.

## Important APIs/Data Structures
Exported APIs are `sdca_regmap_readable()`, `sdca_regmap_writeable()`, `sdca_regmap_volatile()`, `sdca_regmap_deferrable()`, `sdca_regmap_mbq_size()`, `sdca_regmap_count_constants()`, `sdca_regmap_populate_constants()`, `sdca_regmap_write_defaults()`, and `sdca_regmap_write_init()`. Internal lookup helpers locate `sdca_entity` and `sdca_control` from `SDW_SDCA_CTL_*` fields.

## Control Flow
Access checks first validate SDCA control addresses, find the entity/control, verify the requested CNum bit is present, then allow reads/writes based on access mode and non-device-only layers. Constant counting/population walks controls and emits `reg_default` entries for DisCo constants or reset values. Default writing skips device-layer and DC controls, writes default/fixed values, and reads non-volatile hardware registers into cache when no default exists. Init writing sends the parsed raw initialization table to a regmap.

## Dependencies
The file depends on parsed SDCA function data, SoundWire SDCA register macros, regmap defaults/cache behavior, and SDCA public register/access-mode definitions.

## Integration Points
`sdca_class_function.c` installs these callbacks into the function regmap config and uses constant/default/init helpers during probe and boot. `sdca_asoc.c` and IRQ/FDL/HID helpers rely on the resulting regmap access policy.

## Risks
The local source contains a duplicated `!control->has_reset)` line in `sdca_regmap_populate_constants()`, which appears to be a syntax/build risk. MBQ size clamps `nbits / 8` between 1 and 4 bytes, which may be imprecise for non-byte-aligned control sizes. Device-layer-only controls are intentionally inaccessible through the class/function regmap.

## Test/Build Signals
Build should catch the duplicated-token issue. Runtime validation should confirm regmap defaults for DC/reset controls, cache sync across runtime PM, readable/writeable decisions for RW/RO/RW1S/RW1C/DUAL modes, and default writes for fixed/default controls.
