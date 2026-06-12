# Research: sources/linux/drivers/clk/versatile/clk-versatile.c

## Purpose
This file binds the generic ICST helper to the Integrator core module and Versatile core module auxiliary oscillator clock nodes declared directly in DT.

## Important APIs/Data Structures
- `cp_auxosc_params` and `versatile_auxosc_params` define ICST525 and ICST307 limits for the supported boards.
- `cm_auxosc_desc` and `versatile_auxosc_desc` carry VCO and lock offsets.
- `cm_osc_setup()` lazily maps the core module base and registers an ICST clock with `icst_clk_register()`.
- `CLK_OF_DECLARE` entries attach `arm,integrator-cm-auxosc` and `arm,versatile-cm-auxosc`.

## Control Flow
- On first matching node, `cm_osc_setup()` maps the parent core module base into `cm_base`.
- It resolves the first parent clock name, registers the ICST clock, and adds a simple provider on the node.
- Later compatible nodes reuse the same mapped `cm_base`.

## Dependencies
- Depends on OF address parsing, generic ICST registration, and the local parameter descriptors.

## Integration Points
- Provides early auxiliary oscillator clocks for Integrator and Versatile board support.
- Sits above `clk-icst.c`, which does the register encoding and rate logic.

## Risks
- Uses a single static `cm_base`, so it assumes one relevant core module mapping for the life of the system.
- Provider installation return code is ignored.

## Test/Build Signals
- Build success requires `CONFIG_CLK_ICST`.
- Runtime signal is successful `CLK_OF_DECLARE` registration of auxiliary oscillator clocks.
