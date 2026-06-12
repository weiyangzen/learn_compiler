# Research: sources/linux/drivers/clk/socfpga/stratix10-clk.h

## Purpose
Declares the data model and constructor interfaces used by newer SoCFPGA clock-manager drivers such as Stratix 10, Agilex, N5X, and Agilex5.

## Important APIs/Data Structures
- `struct stratix10_clock_data` packages MMIO base plus `clk_hw_onecell_data`.
- Clock descriptor types model several hardware patterns:
  - `struct stratix10_pll_clock`
  - `struct stratix10_perip_c_clock`
  - `struct n5x_perip_c_clock`
  - `struct stratix10_perip_cnt_clock`
  - `struct stratix10_gate_clock`
  - `struct agilex5_pll_clock`
  - `struct agilex5_perip_cnt_clock`
  - `struct agilex5_gate_clock`
- Prototypes such as `s10_register_pll()`, `s10_register_gate()`, `agilex_register_gate()`, and `agilex5_register_pll()` define the cross-file constructor boundary.

## Control Flow
The header itself has no runtime logic. It supports table-driven drivers by giving each implementation a stable descriptor layout and by declaring the low-level registration functions that translate descriptors plus MMIO bases into `clk_hw` instances.

## Dependencies
- `<linux/clk-provider.h>` for core clock framework types.
- Callers depend on architecture-specific DT binding IDs to map descriptor indices to consumer-visible clock IDs.

## Integration Points
- Included by SoCFPGA clock-manager driver sources that build onecell providers.
- Serves as the interface between family-specific table files and shared constructor implementations.

## Risks
- Descriptor drift is a maintenance risk: field order and meaning must stay aligned with every registration helper implementation.
- Because several SoC families share similar but not identical descriptor types, using the wrong constructor for a table would produce subtle runtime breakage.

## Test/Build Signals
- Build signal: central ABI-like header for multiple SoCFPGA clock drivers.
- No tests or logic live here; validation comes from successful builds and correct clock registration/rate behavior in the consuming drivers.
