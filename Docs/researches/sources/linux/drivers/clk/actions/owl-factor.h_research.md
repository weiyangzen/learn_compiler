# Research: sources/linux/drivers/clk/actions/owl-factor.h

## Purpose
Defines the table-driven factor clock format used by Owl drivers and exposes the helper APIs consumed by direct and composite factor clocks.

## Important APIs/Data Structures
- `struct clk_factor_table`: `val`, `mul`, `div`.
- `struct owl_factor_hw`: register field metadata plus factor table pointer and flags.
- `struct owl_factor`: wrapper around `owl_factor_hw` and `owl_clk_common`.
- Macros: `OWL_FACTOR_HW`, `OWL_FACTOR`, `div_mask()`.
- Prototypes: round/recalc/set helpers and `owl_factor_ops`.

## Control Flow
The macros build static objects for registration, while helper prototypes allow composite clocks to reuse the factor encoding logic without constructing separate top-level `struct owl_factor` objects.

## Dependencies
- Includes `owl-common.h`.
- Depends on the implementation in `owl-factor.c`.
- Uses CCF flags such as `CLK_DIVIDER_ALLOW_ZERO`.

## Integration Points
- Embedded directly in the large SoC topology declarations.
- Referenced from `owl-composite.h` for factor-based composite rate blocks.

## Risks
- Factor tables are mutable pointers rather than `const`, which is looser than the usage pattern.
- `div_mask()` assumes width is less than the native integer bit width; oversized widths would overflow the shift.
- Static registration still depends on later probe-time insertion of the regmap pointer.

## Test/Build Signals
- Compile signal is successful expansion of `OWL_FACTOR` and cross-file use of helper prototypes.
- Runtime signal is correct interpretation of factor tables when rates are recalculated or programmed.
