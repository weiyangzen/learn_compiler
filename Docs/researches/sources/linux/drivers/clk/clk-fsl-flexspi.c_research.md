# Research: sources/linux/drivers/clk/clk-fsl-flexspi.c

## Purpose
Implements Layerscape FlexSPI clock exposure as a simple table-based divider clock sourced from a parent clock and backed by a shared MMIO register.

## Important APIs/data structures
- Static `clk_div_table` arrays encode the legal divider values for LS1028A and LX2160A.
- `fsl_flexspi_clk_probe()` is the only runtime function and delegates most behavior to generic divider registration.

## Control flow
- Probe fetches the SoC-specific divider table from match data, acquires the memory resource, maps it with `devm_ioremap()`, resolves the parent clock name from DT, and optionally overrides the output name from `clock-output-names`.
- It then registers a managed divider-table clock over bits `[4:0]` and publishes it as an OF provider.
- The driver avoids `devm_ioremap_resource()` because the parent device may already own the resource.

## Dependencies
- Platform resources and MMIO mapping.
- Generic divider-table clock helper.
- Device-tree parent lookup and provider registration.

## Integration points
- Matches `fsl,ls1028a-flexspi-clk` and `fsl,lx2160a-flexspi-clk`.
- Exposes a single clock that peripheral or flash-controller code can consume.

## Risks
- Resource-sharing constraints are explicit; if the parent device changes ownership assumptions, the manual mapping choice must remain valid.
- The driver trusts the register layout and legal values to match the supplied divider table exactly.

## Test/build signals
- No dedicated tests are present.
- Build/runtime signals are the OF match data, successful managed divider registration, and OF provider creation.
