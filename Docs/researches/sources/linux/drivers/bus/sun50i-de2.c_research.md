# Research: sources/linux/drivers/bus/sun50i-de2.c

## Purpose

This file is a tiny Allwinner A64 DE2 display-engine bus glue driver. It claims the shared SRAM mapping required by the DE2 block and then populates child platform devices below the bus node.

## Important APIs/Data Structures

- `sun50i_de2_bus_probe()` is the only functional path.
- `sunxi_sram_claim()` and `sunxi_sram_release()` are the key external APIs this driver wraps around child population.
- `sun50i_de2_bus_of_match[]` binds the driver to `allwinner,sun50i-a64-de2`.

## Control Flow

- Probe claims SRAM for the device with `sunxi_sram_claim()`.
- If SRAM claim succeeds, it populates the node’s child devices with `of_platform_populate()`.
- Remove releases the SRAM claim with `sunxi_sram_release()`.

## Dependencies

- OF child population.
- Allwinner SRAM framework from `<linux/soc/sunxi/sunxi_sram.h>`.

## Integration Points

- Downstream DE2 child devices rely on this driver to establish the SRAM routing needed for functional access.
- The bus exists purely as a resource-claim and child-population wrapper; there is no local PM or register programming.

## Risks

- `of_platform_populate()` return value is ignored, so child enumeration problems will not fail probe.
- If a child needs SRAM mapping but the claim semantics change, this minimal driver has no extra validation layer.

## Test/Build Signals

- Build signal: built-in registration via `builtin_platform_driver(sun50i_de2_bus_driver)`.
- Runtime signal: successful probe should claim SRAM and create child devices.
- Failure signal: SRAM claim failure is surfaced through `dev_err_probe()`.
