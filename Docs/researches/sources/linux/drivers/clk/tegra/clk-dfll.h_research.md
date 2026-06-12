# Research: sources/linux/drivers/clk/tegra/clk-dfll.h

## Purpose
Declares the external interface and SoC integration contract for the Tegra DFLL implementation.

## Important APIs/data structures
- `struct tegra_dfll_soc_data`: per-SoC integration bundle containing:
  - OPP-owning device
  - maximum supported frequency
  - CVB frequency/voltage table
  - voltage-rail alignment metadata
  - optional clock-trimmer callbacks
- Exported function prototypes:
  - `tegra_dfll_register()`
  - `tegra_dfll_unregister()`
  - `tegra_dfll_runtime_suspend()/resume()`
  - `tegra_dfll_suspend()/resume()`

## Control flow
This header has no runtime logic. It defines the callbacks and data that SoC-specific DFLL platform drivers must supply, and it exposes the lifecycle hooks implemented in `clk-dfll.c`.

## Dependencies
- Platform-device, reset, and basic type headers.
- `cvb.h` for voltage/frequency characterization structures.

## Integration points
- Included by SoC-specific Tegra DFLL wrapper drivers.
- Couples the generic DFLL engine to SoC-specific clock trimmer setup and OPP/CVB characterization.

## Risks
- The contract is narrow but high-impact: if the SoC data or callbacks are incomplete, `clk-dfll.c` probe will fail or program incorrect operating points.
- The header does not encode ownership/lifetime rules for `soc_data`; callers must follow the implementation’s expectations.

## Test/build signals
- Build signal is successful compilation of DFLL shim drivers against this contract.
- Runtime validation comes from successful `tegra_dfll_register()` invocation using a populated `tegra_dfll_soc_data`.
