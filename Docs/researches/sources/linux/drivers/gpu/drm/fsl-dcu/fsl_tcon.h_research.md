# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_tcon.h

## Purpose
This header defines the TCON control register bit used by the fsl-dcu driver and declares the TCON helper interface.

## Important APIs/Data Structures
`struct fsl_tcon` stores a TCON regmap and `ipg_clk`. Register definitions are `FSL_TCON_CTRL1` and `FSL_TCON_CTRL1_TCON_BYPASS`. Declared APIs are init/free plus bypass enable/disable.

## Control Flow
There is no executable logic. Including files call the declarations to manage optional TCON setup and bypass state.

## Dependencies
It includes Linux bit operations and relies on including units to provide `struct device`, `struct regmap`, and `struct clk` declarations through their headers.

## Integration Points
Used by `fsl_tcon.c`, the fsl-dcu platform driver, and the RGB encoder path. The bypass bit is the only TCON register state manipulated by this subset.

## Risks
The small interface hides whether `fsl_tcon_init()` failed or hardware was absent, because the implementation returns `NULL` in both cases. Future non-bypass TCON modes would need more register definitions and state tracking.

## Test/Build Signals
Build signals are successful compilation of `fsl_tcon.c` and fsl-dcu files using this header. Runtime signal is correct bypass control on boards that describe a TCON phandle.
