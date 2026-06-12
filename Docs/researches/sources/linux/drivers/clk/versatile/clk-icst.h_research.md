# Research: sources/linux/drivers/clk/versatile/clk-icst.h

## Purpose
This header defines the descriptor and control-type contract used by the ICST common clock wrapper.

## Important APIs/Data Structures
- `enum icst_control_type` enumerates the supported register layouts for Versatile, Integrator/AP, Integrator/CP, and IM-PD1 variants.
- `struct clk_icst_desc` carries the parameter table plus VCO and lock register offsets.
- Declares `icst_clk_register()` for MMIO bases and `icst_clk_setup()` for preexisting regmap-backed syscons.

## Control Flow
- Callers choose a `clk_icst_desc` and a control type, then invoke one of the constructor helpers declared here.

## Dependencies
- Depends on `struct regmap`, `struct device`, `struct clk`, and `void __iomem *` consumers in the implementation file.

## Integration Points
- Included by `clk-versatile.c` and `clk-impd1.c`.
- Encodes the interface between board-specific DT setup code and the generic ICST implementation.

## Risks
- Picking the wrong `icst_control_type` will silently reinterpret hardware bits incorrectly.
- Offsets and parameter tables come from callers, so the header cannot enforce hardware validity.

## Test/Build Signals
- No direct tests or build rules.
- Correctness is reflected indirectly in successful ICST clock registration and rate changes.
